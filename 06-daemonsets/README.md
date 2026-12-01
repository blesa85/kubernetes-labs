# 06 — DaemonSets

## The problem

A Deployment answers "how many copies?". Some things need a different answer: one copy on every node, like log collectors, monitoring agents or network components. I built a small logger that says which node it's running on, ran it as a Deployment, saw why that doesn't guarantee node coverage, and turned it into a DaemonSet.

## What I did

Same three-node cluster as [lab 01](../01-k3s-cluster).

### A logger as a Deployment

There's no `kubectl create daemonset`, so the starting point is a Deployment:

```bash
kubectl create deployment logger --image=alpine -o yaml --dry-run=client -- /bin/sh -c "while true; do date +\"%Y-%m-%d-%H:%M:%S - Hello from \$NODE_NAME\"; sleep 30; done" | tee logger.yaml
kubectl apply -f logger.yaml
kubectl logs -l app=logger
```

```
2026-12-01-13:47:34 - Hello from 
2026-12-01-13:48:04 - Hello from 
```

`$NODE_NAME` is empty: nothing defines it.

### The node is in the pod, just not in the container

```bash
kubectl get pod -l app=logger -o yaml | more
```

```yaml
  metadata:
    labels:
      app: logger
      pod-template-hash: fb9b4c946
    ownerReferences:
    - kind: ReplicaSet
      name: logger-fb9b4c946
  spec:
    [...]
    nodeName: worker-2
    schedulerName: default-scheduler
```

`nodeName` isn't in `logger.yaml`. The scheduler wrote it after picking a node.

### Passing it in with the Downward API

```yaml
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
```

```bash
kubectl delete -f logger.yaml --now
kubectl apply -f logger.yaml
kubectl logs -l app=logger | sort
```

```
2026-12-01-13:53:07 - Hello from worker-2
```

### Three replicas, three nodes?

```bash
kubectl scale --replicas=3 deployment/logger
kubectl get pods -o wide
```

```
NAME                      READY   STATUS    RESTARTS   AGE    IP          NODE            NOMINATED NODE   READINESS GATES
logger-564fd66566-5q2pz   1/1     Running   0          16s    10.42.0.5   control-plane   <none>           <none>
logger-564fd66566-88qkf   1/1     Running   0          16s    10.42.2.2   worker-1        <none>           <none>
logger-564fd66566-qpt2f   1/1     Running   0          105s   10.42.1.3   worker-2        <none>           <none>
```

One per node this time. Nothing guaranteed it.

### Converting it to a DaemonSet

Three changes to the YAML: `kind: DaemonSet`, no `replicas`, no `strategy`.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  labels:
    app: logger
  name: logger
spec:
  selector:
    matchLabels:
      app: logger
  template:
    [... same pod template, with the NODE_NAME env ...]
```

```bash
kubectl delete -f logger.yaml --now
kubectl apply -f logger.yaml
kubectl get daemonset
```

```
NAME     DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
logger   3         3         3       3            3           <none>          17s
```

```bash
kubectl logs -l app=logger | sort
```

```
2026-12-01-13:57:55 - Hello from control-plane
2026-12-01-13:57:55 - Hello from worker-1
2026-12-01-13:57:55 - Hello from worker-2
2026-12-01-13:58:25 - Hello from control-plane
2026-12-01-13:58:25 - Hello from worker-1
2026-12-01-13:58:25 - Hello from worker-2
```

## What I learned

The scheduler writes `nodeName`, the kubelet only runs what it's given. I expected the pod YAML to have no node yet; it already said `worker-2`. Creating a pod stores it without a node, the scheduler picks one and writes it in, and the kubelet on that node sees a pod with its name and starts it. It's the same thing lab 03 showed from the other side: with no scheduler, `nodeName` stays empty and the pod stays `Pending`.

A pod field isn't an environment variable. The node was in the pod from the start, but the container only sees the variables declared in `env`. `fieldRef` is the Downward API: the pod reads its own fields (node, name, namespace, IP) and gets them as variables. I first thought writing `value: worker-2` by hand would force the pod onto that node. It wouldn't: it's just text, the scheduler never looks at it. Pinning a pod to a node is a job for `nodeName` or `nodeSelector` in the spec.

A Deployment with as many replicas as nodes is luck, not coverage. The scheduler tends to spread pods of the same Deployment, so I got one per node, but two could have landed on the same one. And a fourth node would get nothing: it's still 3 replicas. A DaemonSet ties the count to the nodes: `DESIRED` is the number of eligible nodes, not something I set. Here that's 3, because this control plane has no taint keeping pods away.

`kubectl logs` shows everything since the container started, not the last message. I expected 3 lines and got 6, and thought something had been duplicated. Each pod writes a line every 30 seconds, and by the time I looked each one had written twice: 3 pods, 2 lines each. `sort` lined them up by time, which made them look repeated.

The lab says a DaemonSet has no concept of strategy, and I took that to mean every pod would update at once. Only the field name is gone. A DaemonSet has `updateStrategy`: `RollingUpdate` by default, one node at a time (`maxUnavailable: 1`), or `OnDelete`, where nothing changes until you delete the pod yourself. `kubectl rollout status`, `history` and `undo` work on DaemonSets too. Not tested in this lab: `kubectl explain daemonset.spec.updateStrategy` is the place to start.
