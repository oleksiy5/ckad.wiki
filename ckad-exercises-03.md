# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

# q1

Create a deployment called `webapp` with image `nginx`, label `tire:front` and `2` replicas. Expose the deployment as a NodePort service with name `frontsvc`, port: `80` and NodePort: `30083`.

## a2

`k create deploy webapp --image=nginx --replicas=2 --dry-run=client -oyaml > webapp.txt`

[webapp.txt](https://github.com/oleksiy5/ckad/files/10318934/webapp.txt)

`k expose deploy/webapp --name=frontsvc --type=NodePort --port=80 --target-port=80 --dry-run=client -oyaml > np.txt`

[np.txt](https://github.com/oleksiy5/ckad/files/10319004/np.txt)

# q3
Add a taint to the node `ubuntu` (_or your node "k get node"_) of the cluster. Use the specifcation below:

key: `app_type`, value: `alpha` and effect: `NoSchedule`.

Create a pod called `alpha`, image: `redis` with toleration to `ubuntu` node (or your).



## a3

`k taint nodes ubuntu app_type=alpha:NoSchedule`

`k describe node | grep -i alpha`

`k run alpha --image=redis --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10319135/pod.txt)

_help_

[taint-and-toleration](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

# q4

Apply a lable `app_type=beta` to node `ubuntu` (_or your node "k get node"_). Create a new deployment called `beta-apps` with image:`nginx` and replicas:`3`. Set Node Affinity to the deployment to place the PODs on `ubuntu` node only.

NodeAffinity: `requiredDuringSchedulingIgnoredDuringExecution`



## a4

`k label nodes ubuntu app_type=beta`

`k describe node ubuntu | grep -i app_type`

`k create deploy beta-apps --image=nginx --replicas=3 --dry-run=client -oyaml > dep.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10323014/dep.txt)


_help_

[create deploy](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[label](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#label)

[assign-pod-node](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)


# q5

Create pod named `ng` image `nginx` and expose it on the service named `ngsvc`.

Create a new Ingress Resource for the service: `ngsvc` to be made  

## a5
do do
https://www.youtube.com/watch?v=BiY3b7F96wc (16:33)

# q6

Create pod called `pod-probe`, image `nginx` with a `livenessProbe` using give spec:

/1/ httpGet path: `/index.html`

/2/ httepGet port: `80` 

/3/ initial delay: `5` s, perdio `3` s

## a6

[pod.txt](https://github.com/oleksiy5/ckad/files/10326775/pod.txt)

_help_

[configure-liveness-readiness-startup-probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)


# q7

Create a new pod called `ng01` in the `web` namespace with the image `nginx`. Add a livenessProbe to the container to restart it if the command `ls /var/www/html/probe` fails. This check should start after a delay of `10` s and run every `60` s. 

## a7

`k create ns web`

`k run ng01 --image=nginx --namespace=web --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10326785/pod.txt)

_help_

[configure-liveness-readiness-startup-probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

# q8
Modify pod `ng01` from previous task, to attach file called 'probe' to dir `var`. Change path for livens to check `/var/probe`.

## a8

`k -n web get pod/ng01 -oyaml > pod.txt`

`k delete -f pod.txt --grace-period=0 --force`

[pod.txt](https://github.com/oleksiy5/ckad/files/10326796/pod.txt)

`k create -f pod.txt`

`k -n web get events`

_help_

[configure-liveness-readiness-startup-probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)


# q9
Create a job called `whalesay` with image `docker/whalesay` and command `cowsay Talk to me IaC babe!`.

/1/ Completions: `10`

/2/ backoffLimit: `6`

/3/ restartPolicy: `Never`

This simple job runs the popular cowsay game that was modified by docker ... 

## a9

`kubectl create job whalesay --image=docker/whalesay --dry-run=client -oyaml -- cowsay Talk to me IaC babe! > job.txt`

[job.txt](https://github.com/oleksiy5/ckad/files/10326827/job.txt)

_help_

[job](https://kubernetes.io/docs/concepts/workloads/controllers/job/)

[cmd job](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-job-em-)

# q10

Create a pod called `mpod` with two containers. 

Container 1: name: `jupiter`, image: `nginx`

Container 2: name: `europa`, image: `busybox`, command: `sleep 1h`

Environmental Variables: 
- Container 1: `type: planet`
- Container 2: `type: moon`

## a9

[mpod.txt](https://github.com/oleksiy5/ckad/files/10326839/mpod.txt)


_help_


[init-containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

[pod](https://kubernetes.io/docs/concepts/workloads/pods/) 

# q10

Create a PersistentVolume called `cvol` with size: `50MiB` reclaim policy: `retain`, Access Modes: `RWX` and hostPath: `/opt/data` .

## a10

[pv.txt](https://github.com/oleksiy5/ckad/files/10326856/pv.txt)

_help_

[pv](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

[volumes/#hostpath](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath)

https://www.youtube.com/watch?v=BiY3b7F96wc (16:33)

