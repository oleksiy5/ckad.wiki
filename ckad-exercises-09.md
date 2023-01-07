# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)


# q1

You are tasked to create a secret and consume the secret in a pod using environment variables as follow:

Task

/1/ Create a secret named `another-secret` with a key/value pair; `key1`/`value4`

/2/ Start an nginx pod named `nginx-secret` using container image `nginx`, and add an environment variable exposing the value of the secret key `key1`,
using `COOL_VARIABLE` as the name for the environment variable inside the pod.

## a1

`kubectl create secret generic another-secret --from-literal=key1=value4`

`k get secrets -oyaml`

`k run nginx-secret --image=nginx --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10359531/pod.txt)

`k create -f pod.txt`

k exec -it nginx-secret -- printenv | grep -i cool


# q2

_setup env_

`k create ns prod`

`k -n prod create sa sa-prod`

`k -n prod create deployment app-deploy --image=nginx`

Your application’s namespace requires a specific service account to be used.

Task

Update the `app-deploy` in the `prod` namespace to run as the restricted serviceservice account. The service account has already been created in `prod` namespace.

# a2

`k -n prod get deploy`

`k -n prod get sa`

> name sa-prod

`k explain deploy.spec.template.spec | grep -i serviceAccountName`

`k -n prod edit deploy app-deploy`

> serviceAccountName: sa-prod


# q3

_setup_

[cmd.txt](https://github.com/oleksiy5/ckad/files/10365379/cmd.txt)

`sh cmd.txt`


As a Kubernetes application developer you will often find yourself needing to update a running application. 

_Task_

Please complete the following:

/1/ Update the `app-deploy` in the `prod` namespace with a `maxSurge of 5%` and a `maxUnavailable of 2%` .

/2/ Perform a rolling update of the `app-deploy`, changing the `lfccncf/nginx:1.12.2-alpine` image version to `1.13` .

/3/ Rollback the `app-deploy` to the previous version.


## a3

`k edit deploy/app-deploy`

>   strategy:                                
>     rollingUpdate:            
>       maxSurge: 5%           
>       maxUnavailable: 2% 

`k get deploy/app-deploy -oyaml | grep -C 5 -i rollingUpdate`

`k get deploy/app-deploy -oyaml | grep -C 1 -i image:`

`k set image deploy/app-deploy nginx=lfccncf/nginx:1.13`

`k get deploy/app-deploy -oyaml | grep -C 1 -i image:`

>       containers:
>       - image: lfccncf/nginx:1.13
>         imagePullPolicy: IfNotPresent

`k rollout undo deploy app-deploy`

`k get deploy/app-deploy -oyaml | grep -C 1 -i image:`

>       containers:
>       - image: lfccncf/nginx:1.12.2-alpine
>         imagePullPolicy: IfNotPresent

_help_

> Strategy

> `.spec.strategy` specifies the strategy used to replace old Pods by new ones. `.spec.strategy.type` can be `Recreate` or `RollingUpdate`. `RollingUpdate` is the default value.

> Recreate Deployment

> All existing Pods are killed before new ones are created when `.spec.strategy.type==Recreate`.

> Rolling Update Deployment

> The Deployment updates Pods in a rolling update fashion when `.spec.strategy.type==RollingUpdate`. You can specify `maxUnavailable` and `maxSurge` to control the rolling update process.

> `.spec.strategy.rollingUpdate.maxUnavailable` is an optional field that specifies the maximum number of Pods that can be unavailable during the update process. 

> `.spec.strategy.rollingUpdate.maxSurge` is an optional field that specifies the maximum number of Pods that can be created over the desired number of Pods.


# qXX

A container with in the `poller` pod is hard-coded to connect the `nginxsvc` service on port `90`. As this port changes to `5050` an additional container needs to be added to the `poller` pod which adapts the container to connect to this new port. This should be realized as an `ambassador` container with in the pod.

_Task_

/1/ Update the `nginxsvc` service to serve on port `5050`.

/2/ Add an HA proxy container named `haproxy` bound to port `90` to the `poller` pod and deploy the enhanced pod. Use the image `haproxy` and inject the configuration located at `/opt/KDMC00101/haproxy.cfg`, with a ConfigMap named `haproxy-config`, mounted into the container so that `haproxy.cfg` is available at /usr/local/etc/haproxy/haproxy.cfg. Ensure that you update the args of the poller container to connect to localhost instead of nginxsvc so that the connection is correctly proxied to the new service endpoint. You must not modify the port of the endpoint in poller's args . The spec file used to create the initial poller pod is available in /opt/KDMC00101/poller.yaml

[service](https://kubernetes.io/docs/concepts/services-networking/service/)
[expose](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#expose)

## aXXX

Explanation:
Solution: 
apiVersion: apps/v1 
kind: Deployment metadata:
name: my-nginx spec:
selector: 
matchLabels: 
run: my-nginx 
replicas: 2 
template: 
metadata: labels:
run: my-nginx 
spec: containers:
- name: my-nginx image: nginx ports:
- containerPort: 90
This makes it accessible from any node in your cluster. 
Check the nodes the Pod is running on: kubectl apply -f ./run-my-nginx.yaml
kubectl get pods -lrun=my-nginx -o wide

NAME READY STATUS RESTARTS AGE IP NODE
my-nginx-3800858182-jr4a2 1/1 Running 0 13s 10.244.3.4 kubernetes-minion-905m
my-nginx-3800858182-kna2y 1/1 Running 0 13s 10.244.2.5 kubernetes-minion-ljyd Check your pods' IPs:
kubectl get pods -lrun=my-nginx -o yaml | grep podIP podIP: 10.244.3.4
podIP: 10.244.2.5





# q5

Context
You have been tasked with scaling an existing deployment for availability, and creating a service to expose the deployment within your infrastructure. Task
Start with the deployment named kdsn00101-deployment which has already been deployed to the namespace kdsn00101 . Edit it to:
• Add the func=webFrontEndkey/value label to the pod template metadata to identify the pod for the service definition
• Have 4 replicas

Next, create ana deploy in namespace kdsn00l01 a service that accomplishes the following:
• Exposes the service on TCP port 8080
• is mapped to me pods defined by the specification of kdsn00l01-deployment
• Is of type NodePort
• Has a name of cherry







..
.........................
next
https://www.dumpsolutions.com/CKAD-dumps/

now [Linux Foundation Transcender CKAD vce 2022-Dec-12 By Jerry 12](https://www.dumpsolutions.com/Linux%20Foundation-dumps/linux.foundation.transcender.ckad.vce.2022-dec-12.by.jerry.12q.vce.pdf.html)
log
[Linux Foundation Certshared CKAD vce 2022-Dec-21 By Porter 25q](https://www.dumpsolutions.com/Linux%20Foundation-dumps/linux.foundation.certshared.ckad.vce.2022-dec-21.by.porter.25q.vce.pdf.html)