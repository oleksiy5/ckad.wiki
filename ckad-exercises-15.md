# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

***

# Core Concepts (13%) 

> List all the pods showing name and namespace with a json path expression.

`k get po -A -ojsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.namespace}{"\n"}{end}'`

> Create an rabbitmq pod in a default namespace and verify the pod running.

`k run rabbitmq --image rabbitmq`

> Output the yaml file of the pod you just created without the cluster-specific information

`k get po rabbitmq -oyaml`

> Create the nginx pod with version 1.17.4 and expose it on port 80

`k run nginx --image=nginx:1.17.4 --expose --port 80`

> Change the Image version to 1.15-alpine for the pod you just created and verify the image version is updated

`k set image po/nginx nginx=nginx:1.15-alpine`

> Change the Image version back to 1.17.1 for the pod you just updated and observe the changes

`k set image po/nginx nginx=nginx:1.17.1`

`watch kubectl get po`

> Check the Image version without the describe command

`k get po nginx -oyaml | grep -i image`

> Create a busybox pod with command sleep 3600

`k run busybox --image=busybox  -- sleep 3600`

> Check the connection of the nginx pod from the busybox pod 

`k get po -owide` # get IP

`k exec -it busybox -- sh`

`wget -qO- 192.168.1.9`

> Create a busybox pod and echo message ‘How are you’ and delete it manually

`k run bb --image busybox -- echo 'Hola Spain!'`

`k delete po/bb --grace-period 0 --force`

> Create a busybox pod and echo message ‘How are you’ and have it deleted immediately

...

> Create an nginx pod and list the pod with different levels of verbosity

`k get po -v 7`

> List the nginx pod with custom columns POD_NAME and POD_STATUS

`k get pod -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[].status,CONTAINER:.spec.containers[0].name,IMAGE:.spec.containers[0].image`

> List all the pods sorted by name

`k get po --sort-by={.metadata.name}`

> List all the pods sorted by created timestamp

`k get po --sort-by={.metadata.creationTimestamp}`

# State Persistence (8%) 

> Create a hostPath PersistentVolume named task-pv-volume with storage 10Gi, access modes ReadWriteOnce, storageClassName manual, and volume at /mnt/data and verify.

[pv.txt](https://github.com/oleksiy5/ckad/files/10424291/pv.txt)


> Create a PersistentVolumeClaim of at least 3Gi storage and access mode ReadWriteOnce and verify status is Bound.

[pvc.txt](https://github.com/oleksiy5/ckad/files/10424324/pvc.txt)

> Create a Pod with an image Redis and configure a volume that lasts for the lifetime of the Pod.

[pod.txt](https://github.com/oleksiy5/ckad/files/10424364/pod.txt)

> Exec into the above pod and create a file named file.txt with the text ‘This is called the file’ in the path /data/redis and open another tab and exec again with the same pod and verifies file exist in the same path.

`k exec -it redis -- sh`

> Create an nginx pod with containerPort 80 and with a PersistentVolumeClaim task-pv-claim and has a mouth path "/usr/share/nginx/html".

[pod.txt](https://github.com/oleksiy5/ckad/files/10424491/pod.txt)

`k exec -it redis -- sh`







https://dev.to/vijaydaswani/ckad-exam-practice-exercise-state-persistence-ic8 

*** 

# Multi-Container Pods (10%) 

> Create a Pod with three busybox containers with commands “ls; sleep 3600;”, “echo Hello World; sleep 3600;” and “echo this is the third container; sleep 3600” respectively and check the status

`run busybox --image=busybox --dry-run=client -oyaml -- /bin/sh -c "ls; sleep 3600" > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10422409/pod.txt)

> Check the logs of each container that you just created

`k logs busybox -c busybox1`

`k logs busybox -c busybox2`

`k logs busybox -c busybox3`

> Check the previous logs of the second container busybox2 if any

`k logs busybox -c busybox2 --previous`

> Run command ls in the third container busybox3 of the above pod

`k exec -it busybox -c busybox3 -- ls`

> Show metrics of the above pod containers and puts them into the file.log and verify

`k top pod busybox --containers > file.log`

> Create a Pod with main container busybox and which executes this “while true; do echo ‘Hi I am from Main container’ >> /var/log/index.html; sleep 5; done” and with sidecar container with nginx image which exposes on port 80. Use emptyDir Volume and mount this volume on path /var/log for busybox and on path /usr/share/nginx/html for nginx container. Verify both containers are running.

`k run busybox --image=busybox --dry-run=client -oyaml -- /bin/sh -c "while true; do echo 'Hi I am from Main Container' > /var/log/index.html; sleep 5; done" > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10424130/pod.txt)

`k get po -o wide`

`curl <pod ip>: 80`

> Exec into both containers and verify that main.txt exist and query the main.txt from sidecar container with curl localhost

`k exec -it busybox -c busybox -- sh`

`k exec -it busybox -c nginx -- sh`

***

# Pod Design (20%) 

> Get the pods with label information

`k get po --show-labels`

> Create 5 nginx pods in which two of them is labeled env=prod and three of them is labeled env=dev

`k run nginx1 --image=nginx --labels=env=prod`
`k run nginx2 --image=nginx --labels=env=prod`
`k run nginx3 --image=nginx --labels=env=dev`
`k run nginx4 --image=nginx --labels=env=dev`
`k run nginx5 --image=nginx --labels=env=dev`

> Verify all the pods are created with correct labels

`k get po --show-labels`

> Get the pods with label env=dev

`k get po --selector=env=dev`

> Get the pods with label env=dev and also output the labels

`k get po --selector=env=dev --show-labels`

> Get the pods with label env

`k get po --selector=env --show-labels`

`k get po -l env --show-labels`

> Get the pods with labels env=dev and env=prod

`k get po --selector="env in (dev, prod)"`

> Change the label for one of the pod to env=uat and list all the pods to verify

`k label po/nginx5 --overwrite env=uat`

`k get po -l "env in (dev,prod,uat)" --show-labels`

> Remove the labels for the pods that we created now and verify all the labels are removed

`k label po nginx{1..5} env-`

> Let’s add the label app=nginx for all the pods and verify

`k label po/nginx{1..5} app=nginx`

> Get all the nodes with labels (if using minikube you would get only master node)

`k get nodes --show-labels`

> Label the node (minikube if you are using) nodeName=nginxnode

`k label nodes ubuntu nodeName=nginxnode`

> Create a Pod that will be deployed on this node with the label nodeName=nginxnode

`k explain pod.spec.nodeSelector`

[pod.txt](https://github.com/oleksiy5/ckad/files/10419625/pod.txt)

> Annotate the pods with name=webapp

`k annotate po/nginx{1..5} name=webapp`

`k describe po | grep -i anno`

> Remove the annotations on the pods and verify

`k annotate po/nginx{1..5} name-`

`k describe po | grep -i anno`

> Create a deployment called webapp with image nginx with 5 replicas

`k create deployment webapp --image=nginx --replicas=5`

> Scale the deployment from 5 replicas to 20 replicas and verify

`k scale deployment webapp --replicas=20`

`k get po -l app=webapp`

> Get the deployment rollout status

`k rollout status deployment webapp`

> Get the replicaset that created with this deployment

`k get rs`

> Create a deployment of webapp with image nginx:1.17.1 with container port 80 and verify the image version

`k create deployment webapp --image=nginx:1.17.1 --port=80`

`k describe deploy webapp | grep -i image:`

> Update the deployment with the image version 1.17.4 and verify

`k set image deploy/webapp nginx=nginx:1.17.4`

`k describe deployments.apps webapp | grep -i image:`

> Check the rollout history and make sure everything is ok after the update

`k rollout history deployment webapp`

> Undo the deployment to the previous version 1.17.1 and verify Image has the previous version

`k rollout undo deploy webapp`

> Update the deployment with the image version 1.16.1 and verify the image and also check the rollout history

`k set image deploy webapp nginx=nginx:1.16.1`

> Update the deployment to the Image 1.17.1 and verify everything is ok

`k set image deploy webapp nginx=nginx:1.17.1`

> Update the deployment with the wrong image version 1.100 and verify something is wrong with the deployment

`k set image deploy webapp nginx=ngxin:100`

> Undo the deployment with the previous version and verify everything is Ok

`k rollout undo deploy webapp`

> Check the history of the specific revision of that deployment

`k rollout history deploy webapp`

`k rollout history deploy webapp --revision=7`

> Pause the rollout of the deployment

`k rollout pause deploy webapp`

> Update the deployment with the image version latest and check the history and verify nothing is going on.

`k set image deploy/webapp nginx=nginx:latest`

> Resume the rollout of the deployment

`k rollout resume deployment webapp`

> Check the rollout history and verify it has the new version

`k rollout history deployment webapp --revision 7`

> Apply the autoscaling to this deployment with minimum 10 and maximum 20 replicas and target CPU of 85% and verify hpa is created and replicas are increased to 10 from 1.

`k autoscale deployment webapp --min=10 --max=20 --cpu-percent=85`

`k get hpa`

> Create a Job with an image node which prints node version and also verifies there is a pod created for this job

`kubectl create job nodeversion --image=node -- node -v`

`kubectl get job -w`

`kubectl get pod`

'k logs <pod name>`

> Output the yaml file for the Job with the image busybox which echos “Hello I am from job”

`k create job busybox --image=busybox --dry-run=client -oyaml -- sh -c "echo 'Hello I am from job'"`

> Copy the above YAML file to hello-job.yaml file and create the job

`k create job busybox --image=busybox --dry-run=client -oyaml -- sh -c "echo 'Hello I am from job'" > hello-job.yaml`

`k create -f hello-job.yaml`

> Verify the job and the associated pod is created and check the logs as well

`k logs busybox-8jg28`

> Create the same job and make it run 10 times one after one

`k explain job.spec --recursive | grep -i completions`

`k explain job.spec.completions`

or

[jobspec-v1-batch](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#jobspec-v1-batch)

`k create job busybox --image=busybox --dry-run=client -oyaml -- sh -c "echo 'Hello I am from job'" > hello-job.yaml`

`# add spec.completions: 10`

> Create the same job and make it run 10 times parallel

`# add spec.parallelism: 10`

> Create a Cronjob with busybox image that prints date and hello from kubernetes cluster message for every minute.

`k create cronjob busybox --schedule="*/1 * * * *"  --image=busybox -- sh -c "date; echo Hello I am from K8s cluster"`



https://dev.to/vijaydaswani/ckad-exam-practice-exercise-4fh2
<< NEXT cnoiniu net tatsk

***

# Observability (18%) 


> Create an nginx pod with containerPort 80 and it should only receive traffic only it checks the endpoint / on port 80 and verify and delete the pod

[pod.txt](https://github.com/oleksiy5/ckad/files/10419517/pod.txt)

> Create an nginx pod with containerPort 80 and it should check the pod running at endpoint / healthz on port 80 and verify and delete the pod

[pod.txt](https://github.com/oleksiy5/ckad/files/10419520/pod.txt)

> Create an nginx pod with containerPort 80 and it should check the pod running at endpoint /healthz on port 80 and it should only receive traffic only it checks the endpoint / on port 80. verify the pod

[pod.txt](https://github.com/oleksiy5/ckad/files/10419526/pod.txt)

Check what all are the options that we can configure with readiness and liveness probes

`k explain pod.spec.containers.livenessProbe`

`k explain pod.spec.containers.readinessProbe`

Create the pod nginx with the above liveness and readiness probes so that it should wait for 20 seconds before it checks liveness and re
adiness probes and it should check every 25 seconds.

[pod.txt](https://github.com/oleksiy5/ckad/files/10419534/pod.txt)

Create a busybox pod with this command “echo I am from busybox pod; sleep 3600;” and verify the logs

`k run busybox --image=busybox -- /bin/sh -c "echo I am from busybox pod; sleep 3600;"`

`k logs busybox`

copy the logs of the above pod to the busybox-logs.txt and verify

`k logs busybox > busybox-logs.txt`

`cat busybox-logs.txt`

List all the events sorted by timestamp and put them into file.log and verify

`k get events --sort-by=".metadata.creationTimestamp" > file.log`

Create a pod with an image alpine which executes this command ”while true; do echo ‘Hi I am from alpine’; sleep 5; done” and verify and follow the logs of the pod

`k run alpine --image=alpine -- /bin/sh -c "while true; do echo 'Hi am from alpine'; sleep 5; done"`

`k logs alpine --follow`

Get the memory and CPU usage of all the pods and find out top 3 pods which have the highest usage and put them into the cpu-usage.txt file

`k top pod`

`k top  pod --all-namespaces --sort-by=cpu | head -4`

`k top  pod --all-namespaces --sort-by=cpu | head -4 > cpu-usage.txt`

***

# Services and Networking (13%)

> Create an nginx pod with a yaml file with label my-nginx and expose the port 80

`k run nginx --image=nginx --port=80 --labels=app=my-nginx --dry-run=client -oyaml > pod.txt`

> Create the service for this nginx pod with the pod selector app: my-nginx

`k expose po nginx --dry-run=client -oyaml > svc.txt`

[svc.txt](https://github.com/oleksiy5/ckad/files/10419345/svc.txt)

> Find out the label of the pod and verify the service has the same label

`k get po --show-labels`

`k get svc -o wide`

> Delete the service and create the service again with type NodePort

`k delete svc/nginx`

`k expose po/nginx --name=nginx  --port=80 --type=NodePort --dry-run=client -oyaml > svc.txt`

[svc.txt](https://github.com/oleksiy5/ckad/files/10419350/svc.txt)

> Create the temporary busybox pod and hit the service. Verify the service that it should return the nginx page index.html

`k run bb6 -it --rm --image=busybox -- sh`

`wget -qO- <svc ip>:80`

> Create a NetworkPolicy which denies all ingress traffic

[np.txt](https://github.com/oleksiy5/ckad/files/10419378/np.txt)

***

# Configuration (18%)

> List all the configmaps in the cluster

`k get cm`

> Create a configmap called myconfigmap with literal value appname=myapp

`k create cm myconfigmap --from-literal=appname=myapp`

> Verify the configmap we just created has this data

`k get cm myconfigmap`

> delete the configmap myconfigmap we just created

`k delete cm myconfigmap`

> Create a file called config.txt with two values key1=value1 and key2=value2 and verify the file

`vim config.txt`
or
`cat > config.txt` 

> Create a configmap named keyvalcfgmap and read data from the file config.txt and verify that configmap is created correctly

`k create cm keyvalcfgmap --from-file=config.txt`

`k get cm keyvalcfgmap`

OR

`k get cm keyvalcfgmap -oyaml`

> Create an nginx pod and load environment values from the above configmap keyvalcfgmap and exec into the pod and verify the environment variables and delete the pod

[pod.txt](https://github.com/oleksiy5/ckad/files/10419396/pod.txt) ; #envFrom

`k exec -it po/nginx -- printenv | grep -i key`

> Create an env file file.env with var1=val1 and create a configmap envcfgmap from this env file and verify the configmap

`echo 'var1=val1' > file.env`

`k create cm envcfgmap --from-env-file=file.env`

`k get cm envcfgmap -oyaml`

> Create an nginx pod and load environment values from the above configmap envcfgmap and exec into the pod and verify the environment variables and delete the pod

[pod.txt](https://github.com/oleksiy5/ckad/files/10419414/pod.txt)

`k exec -it nginx -- printenv | grep -i env`

> Create a configmap called cfgvolume with values var1=val1, var2=val2 and create an nginx pod with volume nginx-volume which reads data from this configmap cfgvolume and put it on the path /etc/cfg

`k create cm cfgvolume --from-literal=var1=val1 --from-literal=var2=val2`

`k run nginx --image=nginx --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10419423/pod.txt)

`k exec -it po/nginx -- ls /etc/cfg`

> Create a pod called secbusybox with the image busybox which executes command sleep 3600 and makes sure any Containers in the Pod, all processes run with user ID 1000 and with group id 2000 and verify.

`k run secbusybox --image=busybox --dry-run=client -oyaml -- sh -c "sleep 3600" > pod.txt`

`runAsUser`, `securityContext`

`k exec -it secbusybox -- id`

> Create the same pod as above this time set the securityContext for the container as well and verify that the securityContext of container overrides the Pod level securityContext.

[pod.txt](https://github.com/oleksiy5/ckad/files/10419452/pod.txt)

`k exec -it po/secbusybox -- id`

> Create pod with an nginx image and configure the pod with capabilities NET_ADMIN and SYS_TIME verify the capabilities

[pod.txt](https://github.com/oleksiy5/ckad/files/10419457/pod.txt)

`k exec -it nginx -- sh`

`cd proc/1`, `cat status | grep -i cap`

> _Create a Pod nginx and specify a memory request and a memory limit of 100Mi and 200Mi respectively._
> _Create a Pod nginx and specify a CPU request and a CPU limit of 0.5 and 1 respectively._
> Create a Pod nginx and specify both CPU, memory requests and limits together and verify.

`k run nginx --image=nginx --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10419461/pod.txt)

> Create a Pod nginx and specify a memory request and a memory limit of 100Gi and 200Gi respectively which is too big for the nodes and verify pod fails to start because of insufficient memory.

`Warning  FailedScheduling  10s   default-scheduler  0/1 nodes are available: 1 Insufficient memory. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.`

> Create a secret mysecret with values user=myuser and password=mypassword

`k create secret generic mysecret --from-literal=user=myuser --from-literal=password=mypassword`

> List the secrets in all namespaces

`k get secrets --all-namespaces`

> Output the yaml of the secret created above

`k get secrets -oyaml`

> Create an nginx pod which reads username as the environment variable

[pod.txt](https://github.com/oleksiy5/ckad/files/10419476/pod.txt)

`k exec -it nginx -- printenv | grep -i username`

> Create an nginx pod which loads the secret as environment variables

[pod.txt](https://github.com/oleksiy5/ckad/files/10419480/pod.txt)

`k exec -it nginx -- printenv | grep -i pass`

`k exec -it nginx -- printenv | grep -i user`

> List all the service accounts in the default namespace

`k -n default get serviceaccounts`

> List all the service accounts in all namespaces

`k get sa --all-namespaces`

> Create a service account called admin

`k create sa admin`

> Output the YAML file for the service account we just created

`k get sa admin -oyaml`

> Create a busybox pod which executes this command sleep 3600 with the service account admin and verify

[pod.txt](https://github.com/oleksiy5/ckad/files/10419487/pod.txt)

`k describe po/busybox | grep -i 'Service Account'`
