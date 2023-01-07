# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)


# q1

Create a deployment called `web` with image `nginx`, label `tire:front` and `2` replicas. Expose deployment as a `NodePort` service with named `frontsvc`, port `80` and NodePort `30083`.

## a1

`k create deploy web --image=nginx --replicas=2`

`k label deploy/web tire=front`

`k describe deploy/web | grep -C 2 -i labels`

`k expose deploy/web --name=frontsvc --port=80 --type=NodePort --dry-run=client -oyaml > svc.txt`

[svc.txt](https://github.com/oleksiy5/ckad/files/10365502/svc.txt)


# q2

Add a `taint` to the node `ubuntu` (_or your_) of the cluster. Use the specification below:

key: `apptype`, value: `al` and effect: `NoSchedule`.

Create a pod called `al`, image `redis` with toleration to node `ubuntu`.


## a2

`k get nodes`

> my node ubuntu

`k taint nodes ubuntu apptype=al:NoSchedule`

`k describe nodes | grep -i taints`

`k run al --image=redis --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10365526/pod.txt)

`k create -f pod.txt`

_help_

[taint](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#taint)

[taint-and-toleration](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

# q3

Apply a label type `apptype=b` to node `ubuntu` (_or your_). Create a new deployment called `beta` with image `nginx` and replicas `3`. Set Node Affinity to the deployment to place the POD's on `ubuntu` only.

NodeAffinity:

`requiredDuringSchedulingIgnoredDuringExecution`



## a3

`k create deployment beta1 --image=nginx --replicas=3 --dry-run=client -oyaml > dep.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10365596/dep.txt)

`k label node/ubuntu apptype=b`

`k describe node/ubuntu | grep -i apptype=b`

`k get po` _<< starting after label on node added because of affinity rules_

_help_

[assign-pod-node](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)

# q4

Create a new pod called `ng10` in the `default` ns with the image `nginx`. Add `livenessProbe` to the container to restart it if the command `ls /var/www/html/probe` fails. This check should start after a delay of `10` s and run every `60` s.

## a4

`k run ng10 --image=nginx --dry-run=client -oyaml > pod.txt`

>     livenessProbe:
>       exec:
>         command:
>         - ls
>         - /var/www/html/probe
>       initialDelaySeconds: 10
>       periodSeconds: 60


[pod.txt](https://github.com/oleksiy5/ckad/files/10365633/pod.txt)

# q5

Create a job called `ws` wiht image `docker/whalesay` and command `cowsay Talk to me K8S!`. 
completions: '10'
backoffLimit: `6`
restartPolicy: `Never`

## a5

`kubectl create job ws --image=docker/whalesay --dry-run=client -oyaml -- cowsay "Talk to me K8S!" > j.txt`

> completions: 10

> backoffLimit: 5

> restartPolicy: Never

[pod.txt](https://github.com/oleksiy5/ckad/files/10365654/pod.txt)

_help_

[job cmd](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-job-em-)

[job](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
..
.........................
next
https://www.youtube.com/watch?v=ANeK9cYZDwE
https://www.dumpsolutions.com/CKAD-dumps/
