# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

# _all q OK 1_

# q1
Deploy a pod name `nginx01` using the `nginx:alpine` image. 

## a2

`k run nginx01 --image=nginx:alpine --restart=Never`

# q2
Create a namespace named `apx01` .

## a2
`k create ns apx01`

# q3
Create a new Deployment named `front` with `4` replicas using image `httpd:2.4-alpine` .

## a3
`k create deploy front --image=httpd:2.4-alpine --replicas=4`

# q4
Deploy a `msg` pod using the `redis:alpine` image with the labels set to `tire=msg` .

## a4
`k run msg --image=redis:alpine --labels=tire=msg`
 
`k describe po/msg | grep -C 5 -i labels`

# q5
Create a service `msg-svc` to expose the `redis` deployment in the `db` namespace within the cluster on port `6379`.

## a5

`k create ns db`

`k create deploy redis --image=redis --namespace=db`

`k -n db expose deploy/redis --port=6379 --name=msg-svc`

# q6

Create a pod names `webapp`, image `nginx`, add environmental variable `COLOR=green` .

## a6

`k run webapp --image=nginx --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10312083/pod.txt)

`k create -f pod.txt`

`k exec -it webapp -- sh`

`env | grep COLOR`

# q7 

Create a new ConfigMap named `cm01`. Use the folowing spec:
/1/ DB_NAME=mysql
/2/ DB_HOST=my.dom.com
/3/ DB_PORT=3000

## a7

`k create cm cm01 --from-literal=DB_NAME=mysql --from-literal=DB_HOST=my.dom.com --from-literal=DB_PORT=3000` 

# q8
Create a new Secret named `dbsec` with the folowing data:

/1/ HOST=ora1

/2/ USER=admin

/3/ PASS=1234
 

## a8

`k create secret generic dbsec --from-literal=HOST=ora1 --from-literal=USER=admin --from-literal=PASS=1234`


_help_
[secret](https://kubernetes.io/docs/concepts/configuration/secret/)


# q9
Run pod `appsec` with the `SYS_TIME` capability.

/1/ Use image `ubuntu`.
/2/ SecuritContext: Capability `SYS_TIME`. 

## a9

`k run appsec --image=ubuntu --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10314046/pod.txt)


_help_

[security-context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)

# q9
Create pod `ecom`, image 'nginx' in `com` namespace. Export logs for this pod to `/opt/output/ecom.logs`.

## a9
`k create ns com`

`k run ecom --image=nginx --namespace=com`

`k -n com logs ecom > ecom.logs`

`cat ecom.logs`

# q10
Create a `Persistent Volume` with the given specifivation:

/1/ volume name: `pv-anal`

/2/ storage: `100Mi`

/3/ access mode: `ReadWriteMany`

/4/ host path: `/pv/data-anal`



## a10
`k create -f pv-anal.txt'

[pv-anal.txt](https://github.com/oleksiy5/ckad/files/10317413/pv-anal.txt)

_help_

[configure-persistent-volume-storage](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/)

# q11

Create a `redis` deployment using the image `redis:alpine` with `3 replica` and label `app=redis`. Expose it via a `ClusterIP` service called `redis` on port `6379`. Create a new `Ingress Type` NetworkPolicy called `redis-access` with allows only the pods with label `access=redis` to access the deployment. 

## a11

`k create deployment redis --image=redis:alpine --replicas=3 --dry-run=client -oyaml > dep.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10317439/dep.txt)

`k expose deploy redis --name=redis --port=6379 --target-port=80 --type=ClusterIP --dry-run=client -oyaml > svc.txt`

[svc.txt](https://github.com/oleksiy5/ckad/files/10317459/svc.txt)

[np.txt](https://github.com/oleksiy5/ckad/files/10317469/np.txt)

_help_

[network-policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

[expose](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#expose)

[create deploy](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

# q12

Create a pod called `saga` with two containers:

/1/ Container 1: name `tails` with image `busybox` and command `sleep 3600`.

/2/ Container 2: name `sonic` with image `nginx` and environment variable `NGINX_PORT` with the value `8080`. 

## a12

`k run saga --image=busybox --env="NGINX_PORT=8080" --dry-run=client -oyaml -- /bin/sh -c "sleep 3600" > multi-pod.txt`

[multi-pod.txt](https://github.com/oleksiy5/ckad/files/10317536/multi-pod.txt)

_help_

[run](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#run)

[environment-variable-expose](https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/)
