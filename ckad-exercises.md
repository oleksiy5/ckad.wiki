# ref
[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

# env config

`vim >> esc :set number`

`alias k=kubectl`

`source <(kubectl completion bash | sed 's/kubectl/k/g' ) `

`kubectl run --rm -i -t --image=alpine test-$RANDOM -- sh`
`/ # wget -qO- http://web`

`export ns=default`

`alias k='kubectl -n $ns' // Remember this must be single quote`

`alias kp='k get pods'`

`export do="--dry-run=client -o yaml"`

`// For debug pod's network`

`alias kcmd='k run tmp --restart=Never --rm -i --image=nginx:alpine -- curl -m 5'`

`export now="--force --grace-period 0"`

`alias cr=”k create -f”`

`alias ex=”k exec -it”`

`alias del=”k delete -f”`

`alias c=”clear”`

`alias get=”k get”`

`alias d=”k describe”`

`alias e=”k explain”`

What always works: copy+paste using right mouse context menu

What works in Terminal: Ctrl+Shift+c and Ctrl+Shift+v

What works in other apps like Firefox: Ctrl+c and Ctrl+v


# Q1 _OK 1,2_

Create PV called `log-vol`. It should make use of a `storage class` name `manual`. It should use `RWX `at the access mode and have a size of `1Gi`. The volume should use the hostPath `/opt/volume/nginx`.

Next, create a PVC called `log-cla` requesting minimum of `200Mi` of storage. This PVC should bind to `log-vol`.

Mount this in a pod called `log` at the location `/var/www/nginx`. This pod should use the image `nginx:alpine`.
 
### A1
[pv.txt](https://github.com/oleksiy5/ckad/files/10305757/pv.txt) ; [pvc.txt](https://github.com/oleksiy5/ckad/files/10305785/pvc.txt)

`k run log --image=nginx:alpine --restart=Never --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10305868/pod.txt)

[help](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

# Q2 _OK 1, 2_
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

# Q3 _OK 1, 2_

Create a new deployment called `ng-dep`, with one single container called  `nginx`, image `nginx:1.16` and `4` repliacas. The deployment should be use `RollingUpdate` strategy with `maxSurge=1`, and `maxUnavailable=2`.
Next upgrade the deployment to `1.17`using rolling update.
Finally, once all pods are updated, undo the update and go back to the previous version. 


## A3
`kubectl create deployment ng-dep --image=nginx:1.16 --replicas=4 --dry-run=client -oyaml > dep.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10307816/dep.txt)

`k set image deploy/ng-dep nginx=nginx:1.17`

`k rollout undo deploy/ng-dep`

help [deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

# Q4 _OK 1, 2_

Create a `redis` deployment with the following parameters:

/1/ Name of the deployment should be 'redis' using the `redis:alpine` image. 

/2/ It should have exactly `1` replica.

/3/ The container should request for `.2` CPU. 

/4/ It should use the label `app=redis`.

/5/ It should mount exactly 2 volumes:


/a/ An empty directory volume called `data` at path `/redis-master-data` .

/b/ A configmap volume called `redis-config` at path `/redis-master`.

/c/ The container should expose the port `6379`.



## A4

`k create cm redis-config --from-literal=PAR01=10`

`k create deployment redis --image=redis:alpine --replicas=1 --dry-run=client -oyaml > dep.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10311903/dep.txt)

_help:_

[deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

[configmap](https://kubernetes.io/docs/concepts/configuration/configmap/)

[volumes](https://kubernetes.io/docs/concepts/storage/volumes/)

[manage-resources-containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

