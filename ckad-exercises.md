# pv, pvc
### Q1
Create PV called `log-vol`. It should make use of a `storage class` name `manual`. It should use `RWX `at the access mode and have a size of `1Gi`. The volume should use the hostPath `/opt/volume/nginx`.

Next, create a PVC called `log-cla` requesting minimum of `200Mi` of storage. This PVC should bind to `log-vol` .

Mount this in a pod called `log` at the location `/var/www/nginx`. This pod should use the image `nginx:alpine` . 
### A1
[pv.txt](https://github.com/oleksiy5/ckad/files/10305757/pv.txt) ; [pvc.txt](https://github.com/oleksiy5/ckad/files/10305785/pvc.txt)

`k run log --image=nginx:alpine --restart=Never --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10305868/pod.txt)

[help](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

# Q2
Create a pod called `time-check` in the `time` namespace. This pod should run a container called `time-check` that use the `busybox` image.

/1/ Create a config map called `time-config`  with the data `TIME_FREQ=10` in the same namespace.

/2/ The `time-check` container should run the command: `while true; do date; sleep $TIME_FREQ; done` and write the result to the location `/opt/time/time-check.log` .

/3/ Tha path `/opt/time` on the pod should mount a volume that lasts the lifetime of this pod.

### A2
`k create ns time`

`k create cm time-config --from-literal=TIME_FREQ=10 --namespace=time`

`k run time-check --image=busybox --namespace=time --dry-run=client -oyaml > pod.yaml`


[pod.txt](https://github.com/oleksiy5/ckad/files/10307237/pod.txt)

help: [volumes](https://kubernetes.io/docs/concepts/storage/volumes/) ; [configmap](https://kubernetes.io/docs/concepts/configuration/configmap/) ; 

# Q3
Create a new deployment called `ng-dep`, with one single container called  `nginx`, image 'nginx:1.16' and '4' repliacas. The deployment should be use `RollingUpdate` strategy with `maxSurge=1`, and `maxUnavailable=2`.
Next upgrade the deployment to `1.17`using rolling update.
Finally, once all pods are updated, undo the update and go back to the previous version. 


## A3
`kubectl create deployment ng-dep --image=nginx:1.16 --replicas=4 --dry-run=client -oyaml > dep.txt`

help [deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)