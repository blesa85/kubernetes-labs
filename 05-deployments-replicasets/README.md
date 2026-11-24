# 05 — Deployments and ReplicaSets

## The problem

A bare pod dies and stays dead (labs 02 and 03). A Deployment keeps N copies running, scales them, and changes their version without cutting the service. It does that through ReplicaSets. I wanted to follow the chain Deployment → ReplicaSet → Pod through scaling, several image changes, a broken image and two rollbacks, and keep an eye on the revision history the whole time.

## What I did

Same three-node cluster as [lab 01](../01-k3s-cluster).

### Creating it

```bash
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml | tee nginx-deployment.yaml | kubectl apply -f -
```

One line, three steps: generate the YAML without creating anything, save a copy with `tee`, and pass it on to `apply`, where `-f -` means "read from stdin" (the pipe).

```bash
kubectl get deployment
kubectl get replicaset
kubectl get pods -o wide
```

```
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
nginx   1/1     1            1           13s

NAME               DESIRED   CURRENT   READY   AGE
nginx-56c45fd5ff   1         1         1       19s

NAME                     READY   STATUS    RESTARTS   AGE   IP          NODE       NOMINATED NODE   READINESS GATES
nginx-56c45fd5ff-v5dkr   1/1     Running   0          26s   10.42.1.2   worker-2   <none>           <none>
```

### History and annotations

```bash
kubectl rollout history deployment/nginx
kubectl annotate deployment/nginx kubernetes.io/change-cause="initial deployment"
kubectl rollout history deployment/nginx
```

```
REVISION  CHANGE-CAUSE
1         <none>

REVISION  CHANGE-CAUSE
1         initial deployment
```

### Scaling: no new revision

`replicas: 12` in the file, then:

```bash
kubectl apply -f nginx-deployment.yaml
kubectl get deployments -o wide
kubectl rollout history deployment/nginx
```

```
NAME    READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES   SELECTOR
nginx   12/12   12           12          5m51s   nginx        nginx    app=nginx

REVISION  CHANGE-CAUSE
1         initial deployment
```

Twelve pods, still revision 1. The live object explains why:

```bash
kubectl get deployment/nginx -o yaml
```

```yaml
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
  generation: 3
spec:
  replicas: 12
  revisionHistoryLimit: 10
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    [...]
```

`generation` counts every change to the spec. `revision` only moves when `spec.template` changes. `replicas` sits outside the template.

### A step I skipped

The lab changes the image to `nginx:stable` at this point. I didn't write the new file, so I applied the same one again:

```bash
kubectl apply -f nginx-deployment.yaml && kubectl rollout status deployment/nginx
kubectl get replicaset
```

```
deployment.apps/nginx configured
deployment "nginx" successfully rolled out

NAME               DESIRED   CURRENT   READY   AGE
nginx-56c45fd5ff   12        12        12      10m
```

Nothing changed, so no new ReplicaSet and no new revision. But I annotated as if it had worked:

```bash
kubectl annotate deployment/nginx kubernetes.io/change-cause="change image to nginx:stable"
kubectl rollout history deployment/nginx
```

```
REVISION  CHANGE-CAUSE
1         change image to nginx:stable
```

Revision 1 still runs plain `nginx`. This label comes back at the end.

### Rolling update: `nginx:alpine`

```bash
kubectl set image deployment/nginx nginx=nginx:alpine && kubectl rollout status deployment/nginx
```

```
Waiting for deployment "nginx" rollout to finish: 0 out of 12 new replicas have been updated...
Waiting for deployment "nginx" rollout to finish: 3 out of 12 new replicas have been updated...
Waiting for deployment "nginx" rollout to finish: 6 out of 12 new replicas have been updated...
Waiting for deployment "nginx" rollout to finish: 7 out of 12 new replicas have been updated...
[...]
Waiting for deployment "nginx" rollout to finish: 1 old replicas are pending termination...
deployment "nginx" successfully rolled out
```

The events in `describe` show the order:

```
Scaled up replica set nginx-75f5b9c75d from 0 to 3
Scaled down replica set nginx-56c45fd5ff from 12 to 9
Scaled up replica set nginx-75f5b9c75d from 3 to 6
Scaled down replica set nginx-56c45fd5ff from 9 to 8
Scaled up replica set nginx-75f5b9c75d from 6 to 7
[...]
```

25% of 12 is 3. `maxSurge` allows 15 pods in total, `maxUnavailable` requires at least 9 available. So: +3 new (15 total), −3 old (9 left), +3 new (15 again), and from there one in, one out.

### `nginx:perl`

```bash
kubectl set image deployment/nginx nginx=nginx:perl
kubectl annotate deployment/nginx kubernetes.io/change-cause="change image to nginx:perl"
kubectl describe deployment/nginx
```

```
OldReplicaSets:  nginx-56c45fd5ff (0/0 replicas created), nginx-75f5b9c75d (0/0 replicas created)
NewReplicaSet:   nginx-55fd4f6b76 (12/12 replicas created)
```

The old ReplicaSets aren't deleted. They stay at 0.

```
REVISION  CHANGE-CAUSE
1         change image to nginx:stable
2         change image to nginx:alpine
3         change image to nginx:perl
```

### A broken image: `nginx:bananas`

```bash
kubectl set image deployment/nginx nginx=nginx:bananas
kubectl describe deployment/nginx
```

```
Replicas:               12 desired | 6 updated | 15 total | 9 available | 6 unavailable
[...]
OldReplicaSets:  nginx-56c45fd5ff (0/0 replicas created), nginx-75f5b9c75d (0/0 replicas created), nginx-55fd4f6b76 (9/9 replicas created)
NewReplicaSet:   nginx-9946c8c47 (6/6 replicas created)
```

The same arithmetic, stuck: the new pods never become available, so the old ReplicaSet can't go below 9, and the new one can only grow to the 15-pod ceiling. 9 pods still serving, 6 failing, and the rollout stops there. I didn't annotate this one.

### Rolling back

```bash
kubectl rollout undo deployment/nginx && kubectl rollout status deployment/nginx
```

```
Waiting for deployment "nginx" rollout to finish: 9 out of 12 new replicas have been updated...
[...]
deployment "nginx" successfully rolled out
```

It starts at 9 out of 12, not at 0: the ReplicaSet it goes back to already had 9 pods running.

```
REVISION  CHANGE-CAUSE
1         change image to nginx:stable
2         change image to nginx:alpine
4         change image to nginx:perl
5         change image to nginx:perl
```

```bash
kubectl rollout undo deployment/nginx --to-revision=1 && kubectl rollout status deployment/nginx
kubectl rollout history deployment/nginx
```

```
REVISION  CHANGE-CAUSE
2         change image to nginx:alpine
4         change image to nginx:perl
5         change image to nginx:perl
6         change image to nginx:stable
```

## What I learned

The pod name is the whole chain. `nginx-56c45fd5ff-v5dkr` is the Deployment, then the ReplicaSet hash, then a random suffix for the pod. I first read `nginx` as the image name; it's the Deployment's, and they only match because `kubectl create deployment nginx --image=nginx` uses the same word twice. The hash comes from the pod template, which is why going back to revision 1 brought back `nginx-56c45fd5ff` itself.

A new version means a new pod template, not a changed file. I expected scaling to 12 to create revision 2. It didn't: `generation` went up, `revision` stayed at 1. Only changes under `spec.template` need a new ReplicaSet, and only those count as revisions.

`maxSurge` and `maxUnavailable` are just arithmetic. 25% of 12 is 3, so between 9 and 15 pods during a rollout. That explains the first steps of the `alpine` update (+3, −3, +3) and why `bananas` froze at 9 good pods and 6 broken ones instead of taking everything down.

A rollback doesn't create or delete anything. I thought revision 3 had been deleted and a new revision 5 created. It's the same ReplicaSet, scaled back up and renumbered to the next free number. The old ReplicaSets are kept at 0 for exactly this, which is why the rollback is so fast.

`CHANGE-CAUSE` is free text, and my history ended up lying twice. Revision 6 says `nginx:stable` but runs `nginx`, because I annotated a change that never happened. Revision 4 says `nginx:perl` but was `bananas`, because I skipped its annotation and it inherited the previous one. Nobody checks that label. To know what a revision really runs: `kubectl rollout history deployment/nginx --revision=N`, or `kubectl get replicaset -o wide` and its `IMAGES` column.
