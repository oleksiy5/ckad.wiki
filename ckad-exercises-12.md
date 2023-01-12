# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)

# cover range

![obraz](https://user-images.githubusercontent.com/17309300/211137160-9776f657-7bbd-41c5-8460-f08e07fc0712.png)

***

> List all the pods showing name and namespace with a json path expression

`kubectl get pods -o=jsonpath="{.items[*]['metadata.name', 'metadata.namespace']}"`

> Create the nginx pod with version 1.17.4 and expose it on port 80

'k run nginx --image=nginx:1.17.4 --restart=Never --port=80'

> Change the Image version to 1.15-alpine for the pod you just created and verify the image version is updated

`k set image pod/nginx nginx=nginx:1.15-alpine`

> Change the Image version back to 1.17.1 for the pod you just updated and observe the changes

`k get po/nginx -oyaml | grep -i 'image: ng'`

`k set image pod/nginx nginx=nginx:1.17.1`

`k get po/nginx -oyaml | grep -i 'image: ng'`

> Check the Image version without the describe command

`k get po/nginx -o jsonpath='{.spec.containers[].image}'`

> If pod crashed check the previous logs of the pod

'k logs busybox -p'

> Create a busybox pod and echo message ‘How are you’ and have it deleted immediately

`k run busybox --image=nginx --restart=Never -it --rm -- echo "How are you"`

> Create an nginx pod and list the pod with different levels of verbosity

`k run nginx --image=nginx --restart=Never --port=80`

`k get po nginx --v=7`

`k get po nginx --v=8`

`k get po nginx --v=9`

> List the nginx pod with custom columns POD_NAME and POD_STATUS

`k get po -o=custom-columns="POD_NAME:.metadata.name, CR_DATE:.metadata.creationTimestamp, IMAGE:.spec.containers[].image"`

> List all the pods sorted by creation time

`k get po --sort-by=.metadata.creationTimestamp --all-namespaces -o=custom-columns="NAME:.metadata.name,CR_DATE:.metadata.creationTimestamp"`

> Create a Pod with three busy box containers with commands “ls; sleep 3600;”, “echo Hello World; sleep 3600;” and “echo this is the third container; sleep 3600” respectively and check the status.

`k run busybox --image=busybox --dry-run=client  -oyaml  -- sh -c 'ls; sleep 3600' > mp.txt`

[mp.txt](https://github.com/oleksiy5/ckad/files/10388933/mp.txt)

> Show metrics of the above pod containers and puts them into the file.log and verify

'k top pod busybox --containers > file.log'

> Create a Pod with main container busybox and which executes this “while true; do echo ‘Hi I am from Main container’ >> /var/log/index.html; sleep 5; done” and with sidecar container with nginx image which exposes on port 80. Use emptyDir Volume and mount this volume on path /var/log for busybox and on path /usr/share/nginx/html for nginx container. Verify both containers are running.

`k run busybox --image=busybox --port=80 --dry-run=client -oyaml -- sh -c 'cmd' > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10388992/pod.txt)


> Create 5 nginx pods in which two of them is labeled env=prod and three of them is labeled env=dev

`k run p1 --image=nginx --labels=env=prod`

`k run p2 --image=nginx --labels=env=prod`

`k run p3 --image=nginx --labels=env=dev`

`k run p4 --image=nginx --labels=env=dev`

`k run p5 --image=nginx --labels=env=dev`

> Get the pods with label env=dev

`k get po -l env=dev`

> Get the pods with label env

`k get po -l env`

> Get the pods with labels env=dev and env=prod

`k get po -l "env in (dev, prod)"`

> Change the label for pods from env=prod to env=uat and list all the pods to verify

`k label pod -l env=prod env=uat --overwrite`

> Remove the labels for the pods that has label env=uat

`k label pod -l env=uat env- --overwrite`

> Let’s add the label app=nginx for all the pods and verify

`k label po p{1..5} app=nginx`

> Label the node (minikube if you are using) nodeName=nginxnode

`k label nodes ubuntu nodeName=nginxnode`

> Create a Pod that will be deployed on this node with the label nodeName=nginxnode

`k run ng --image=nginx --dry-run=client -oyaml > ng.txt`

`k explain pod.spec.nodeSelector`

[ng.txt](https://github.com/oleksiy5/ckad/files/10389277/ng.txt)
 
> Create a hostPath PersistentVolume named task-pv-volume with storage 10Gi, access modes ReadWriteOnce, storageClassName manual, and volume at /mnt/data and verify

[pv.txt](https://github.com/oleksiy5/ckad/files/10390327/pv.txt)

`k get pv`

_help_ [configure-persistent-volume-storage](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/)

> Create a PersistentVolumeClaim of at least 3Gi storage and access mode ReadWriteOnce and verify status is Bound

[pvc.txt](https://github.com/oleksiy5/ckad/files/10390359/pvc.txt)

`k get pvc`

> Create a Pod with an image Redis and configure a volume that lasts for the lifetime of the Pod

`k run r --image=redis --dry-run=client -oyaml > r.txt`


[r.txt](https://github.com/oleksiy5/ckad/files/10390398/r.txt) _ver. with pv and pvc_

[r.txt](https://github.com/oleksiy5/ckad/files/10390442/r.txt) _ver. with emptyDir_

> Create a configmap called myconfigmap with literal value appname=myapp

`k create cm myconfigmap --from-literal=appname=myapp`

> Create a file called config.txt with two values key1=value1 and key2=value2 and verify the file. Create a configmap named keyvalcfgmap and read data from the file config.txt and verify that configmap is created correctly.

`k create cm keyvalcfgmap --from-file=config.txt`

>  Create an nginx pod and load environment values from the above configmap keyvalcfgmap and exec into the pod and verify the environment variables and delete the pod.

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10392185/p.txt)

`k exec -it nginx -- printenv | grep -i key`

_help_ (configure-pod-configmap)[https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/]

> Create an env file file.env with var1=val1 and create a configmap envcfgmap from this env file and verify the configmap.

`echo var1=val1 > file.env`

`k create cm envcfgmap --from-env-file=file.env`

> Create an nginx pod and load environment values from the above configmap envcfgmap and exec into the pod and verify the environment variables and delete the pod.

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10392250/p.txt)

_or_

[p.txt](https://github.com/oleksiy5/ckad/files/10392343/p.txt)

`k exec -it nginx -- printenv | grep -i var1`


> Create a configmap called cfgvolume with values var1=val1, var2=val2 and create an nginx pod with volume nginx-volume which reads data from this configmap cfgvolume and put it on the path /etc/cfg

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10397856/p.txt)

`k exec -it nginx -- sh`

> Create a pod called secbusybox with the image busybox which executes command sleep 3600 and makes sure any Containers in the Pod, all processes run with user ID 1000 and with group id 2000 and verify.

`k run secbusybox --image=busybox --dry-run=client -oyaml -- sleep 3600 > p.txt`

`explain pod.spec | grep -i securityContext`

[p.txt](https://github.com/oleksiy5/ckad/files/10397876/p.txt)

`k exec -it secbusybox -- id`

> Create the same pod as above this time set the securityContext for the container as well and verify that the securityContext of container overrides the Pod level securityContext.

`explain pod.spec.containers | grep -i securityContext`

`k run secbusybox --image=busybox --dry-run=client -oyaml -- sleep 3600 > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10397920/p.txt)

`k exec -it secbusybox -- id`

> Create pod with an nginx image and configure the pod with capabilities NET_ADMIN and SYS_TIME verify the capabilities

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10397936/p.txt)

`kubectl exec -it nginx -- sh`

`cd /proc/1`

`cat status`

> Create a Pod nginx and specify a memory request and a memory limit of 100Mi and 200Mi respectively.

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10397954/p.txt)

> Create a Pod nginx and specify a CPU request and a CPU limit of 0.5 and 1 respectively.

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10397974/p.txt)

> Create a Pod nginx and specify both CPU, memory requests and limits together and verify.

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10397989/p.txt)

> Create a secret mysecret with values user=myuser and password=mypassword

`k create secret generic mysecret --from-literal=user=myuser --from-literal=password=mypassword`

> Create an nginx pod which reads username as the environment variable.

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10398030/p.txt)

`k exec -it nginx -- env | grep -i user`

`k exec -it nginx -- env | grep -i pass`

> Create an nginx pod which loads the secret as environment variables

`k run nginx --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10398130/p.txt)

`k exec -it nginx -- env | grep -i user`

`k exec -it nginx -- env | grep -i pass`

> Create a service account called admin.

`k create serviceaccount admin`

> Output the YAML file for the service account we just created.

`k get sa admin -oyaml`

> Create a busybox pod which executes this command sleep 3600 with the service account admin and verify.

`explain pod.spec --recursive | grep -i serviceAccount`

`k run busybox --image=busybox --dry-run=client -oyaml -- sh -c "sleep 3600" > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10398160/p.txt)

> Create an nginx pod with containerPort 80 and it should only receive traffic only it checks the endpoint / on port 80 and verify and delete the pod.

`k run nginx --image=nginx --port=80 --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10398191/p.txt)

> Create an nginx pod with containerPort 80 and it should check the pod running at endpoint / healthz on port 80 and verify and delete the pod.

`k run nginx --image=nginx --port=80 --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10398204/p.txt)

> Create an nginx pod with containerPort 80 and it should check the pod running at endpoint /healthz on port 80 and it should only receive traffic only it checks the endpoint / on port 80. verify the pod.

`k run nginx --image=nginx --port=80 --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10398217/p.txt)

> Check what all are the options that we can configure with readiness and liveness probes

`k explain pod --recursive | grep -C 3 -i nessprobe`

>  Create the pod nginx with the above liveness and readiness probes so that it should wait for 3 seconds before it checks liveness and readiness probes and it should check every 3 seconds.

`k run nginx --image=nginx --port=80 --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10398236/p.txt)

> Create a busybox pod with this command “echo I am from busybox pod; sleep 3600;” and verify the logs.

`k run busybox --image=busybox -- sh -c "echo I am from busybox pod; sleep 3600;"`

`k logs busybox`

> copy the logs of the above pod to the busybox-logs.txt and verify

`k logs busybox > busybox-logs.txt`

> List all the events sorted by timestamp and put them into file.log and verify

`k get events -oyaml`

`k get events --sort-by=.metadata.creationTimestamp > file.log`

>  Create a pod with an image alpine which executes this command ”while true; do echo ‘Hi I am from alpine’; sleep 5; done” and verify and follow the logs of the pod.

`k run alpine --image=alpine -- sh -c "while true; do echo 'Hi I am from alpine'; sleep 5; done"`

> Get the memory and CPU usage of all the pods and find out top 3 pods which have the highest usage and put them into the cpu-usage.txt file

`kubectl top pod --all-namespaces | sort --reverse --key 3 --numeric | head -3`

`kubectl top pod --all-namespaces | sort --reverse --key 3 --numeric | head -3 > cpu-usage.txt`

> Create an nginx pod with a yaml file with label my-nginx and expose the port 80.

`k run my-nginx --image=nginx --port=80`

`k expose pod/my-nginx --port=80`

> Create the service for this nginx pod with the pod selector app: my-nginx

[s.txt](https://github.com/oleksiy5/ckad/files/10398773/s.txt)

`k label po/my-nginx app=my-nginx`


https://medium.com/bb-tutorials-and-thoughts/practice-enough-with-these-questions-for-the-ckad-exam-2f42d1228552 

https://github.com/dgkanatsios/CKAD-exercises

https://skillcertpro.com/product/certified-kubernetes-application-developer-ckad-exam-questions/ 


