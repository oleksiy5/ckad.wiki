# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

# q1

Create namespace `mars`.
Create deployment named `api01`, image `nginx`, port `80`. 
Then implement a liveness-probe which checks the container to be reachable on port `80`. Initially the probe should wait `10`, periodically `15` seconds.

## a1

`k create ns mars`

`k create deployment api --image=nginx --port=80 --namespace=mars --dry-run=client -oyaml > dep.txt`


[dep.txt](https://github.com/oleksiy5/ckad/files/10328248/dep.txt)

`k -n mars logs <pod name>`

_help_

[cmd deploy](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[probe](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

https://killer.sh/course/preview/052229bd-1062-44a4-8aae-f50d0770165a 