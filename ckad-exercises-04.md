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

# q2

Create namespace `space`. 

Create ServiceAccount names `sa-deploy` in the namespace `space`.

Create new deployment named `sun` with `4` replicas of image `nginx:1.17.3-alpine` in namespace `space`. The deployment and its pods should use the ServiceAccount `sa-deploy`.

Expose the deployment internally using a `ClusterIP` Service named `sun-svc` on port `9999`. The nginx containers should run as default on port `80`. 

Create command to to check if all pods are running on occasion. Write that command into file `test-sun.sh`. The command should use `kubectl`.

## a2

`k create ns space`

`k create sa sa-deploy --namespace=space`

`k create deploy sun --image=nginx:1.17.3-alpine --namespace=space --replicas=4  --dry-run=client -oyaml > dep.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10328266/dep.txt)

`k expose deploy sun --name=sun-svc --namespace=space --port=9999 --target-port=80 --type=ClusterIP --dry-run=client -oyaml > svc.txt`

[svc.txt](https://github.com/oleksiy5/ckad/files/10328300/svc.txt)

_test_

`k -n space run tmp --restart=Never --rm -it --image=nginx:alpine -- curl -m 5 sun-svc:9999`

_or_

`k run tmp --restart=Never --rm -it --image=nginx:alpine -- curl -m 5 sun-svc.space:9999`

_and_

`k -n space get deployment sun`

[test-sun.txt](https://github.com/oleksiy5/ckad/files/10328313/test-sun.txt)

`sh test-sun.txt`

_help_

[service-account](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)

[cmd expose](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#expose)

# q3

--create file to upload deploy and svc doned IP

sh script
--
k create ns earth

--deployment nginx:1.16.1-alpine name earth-web

[env-ioc.txt](https://github.com/oleksiy5/ckad/files/10328373/env-ioc.txt)


Management of EarthAG recorded that one of their Services stopped working. Dirk, the administrator, left already for the long weekend. All the information they could give you is that it was located in Namespace earth and that it stopped working after the latest rollout. All Services of EarthAG should be reachable from inside the cluster.

Find the Service, fix any issues and confirm its working again. Write the reason of the error into file /opt/course/p3/ticket-654.txt so Dirk knows what the issue was.

## a3

https://killer.sh/course/preview/052229bd-1062-44a4-8aae-f50d0770165a 