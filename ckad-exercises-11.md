# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)

# cover range

![obraz](https://user-images.githubusercontent.com/17309300/211137160-9776f657-7bbd-41c5-8460-f08e07fc0712.png)

***

# ingress

_setup_

`k create configmap cm-ng --from-literal=key1=foo --from-literal=key2=boo`

[ng2.txt](https://github.com/oleksiy5/ckad/files/10367727/ng2.txt)
[ng1.txt](https://github.com/oleksiy5/ckad/files/10367728/ng1.txt)

`k expose deploy ng1`

`k expose deploy ng2`

`k get svc`

`curl <ip svc 1>:<port>` 

`curl <ip svc 2>:<port>`

_create ingress_

`kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.5.1/deploy/static/provider/cloud/deploy.yaml
`

`kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s`

[ingress.txt](https://github.com/oleksiy5/ckad/files/10367816/ingress.txt)

`k create -f ingress.txt`

`kubectl port-forward --namespace=ingress-nginx service/ingress-nginx-controller 8080:80`

_test_

`http://ng1.localdev.me:8080/`

> foo

`http://ng2.localdev.me:8080/`

> boo


_help_

> kubectl create ingress NAME --rule=host/path=service:port[,tls[=secret]]

> kubectl create ingress simple --rule="foo.com/bar=svc1:8080,tls=my-cert"

[ingress-nginx/deploy](https://kubernetes.github.io/ingress-nginx/deploy/)

[kubernetes-ingress-for-beginners](https://thenewstack.io/kubernetes-ingress-for-beginners/)

![obraz](https://user-images.githubusercontent.com/17309300/211177154-62af50ae-7a77-4d3e-a867-fa1ca88bf7a0.png)


[ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)


***


# resourcequotas

`k api-resources | grep -i resource`

`k get quota`

`k create priorityclass high`

[quota.txt](https://github.com/oleksiy5/ckad/files/10367891/quota.txt)

[pod-h.txt](https://github.com/oleksiy5/ckad/files/10367893/pod-h.txt)

`k get quota`

_help_

[resource-quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)



***


# customresourcedefinitions

[crd.txt](https://github.com/oleksiy5/ckad/files/10367904/crd.txt)

[crontab.txt](https://github.com/oleksiy5/ckad/files/10367905/crontab.txt)

`k get crontab`

_help_

[custom-resource-definitions](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)


***


# horizontal-pod-autoscale (_hpa_)

Apply the autoscaling to this deployment with minimum `10` and maximum `20` replicas and target CPU of `85%` and verify `hpa` is created and replicas are increased to `10` from `1`.

`k create deployment webapp --image=nginx`

`k autoscale deploy webapp --min=10 --max=20 --cpu-percent=85`

`kubectl get hpa`

`kubectl get pod -l app=webapp`

_help_

[hpa](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)


***

# sidecar-container

_Sidecar containers let you run two tightly coupled containers together. Sidecar containers are containers that are needed to run alongside the main container. The two containers share resources like pod storage and network interfaces. The sidecar containers can also share [storage volumes](https://kubernetes.io/docs/concepts/storage/volumes/) with the main containers, allowing the main containers to access the data in the sidecars. The main and sidecar containers also share the pod network, and the pod containers can communicate with each other on the same network using localhost or the pod’s IP, reducing latency between them. Sidecar containers allow you to enhance and extend the functionalities of the main container without having to modify its codebase. Additionally, the sidecar container application can be developed in a different language than that of the main container application, offering increased flexibility._

Create `sidecar` container based on following spec:
- main container called `main-app`, image `nginx`, 
- saidcar container called `sc-app`, image `busybox`, command `"sh","-c","while true; do cat /var/log/nginx/access.log; sleep 30; done"`
- both containers should shared the same volume `/var/log/nginx` 


[sc.txt](https://github.com/oleksiy5/ckad/files/10370278/sc.txt)

`k exec -it webapp -c main-app -- sh`

`k exec -it webapp -c sc-app -- sh`


***

# init-containers

_A [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) can have multiple containers running apps within it, but it can also have one or more init containers, which are run before the app containers are started._
_Init containers are exactly like regular containers, except:_
_- Init containers always run to completion._
_- Each init container must complete successfully before the next one starts._

Create main container with with two init containers:

[ic.txt](https://github.com/oleksiy5/ckad/files/10370339/ic.txt)

_help_

[init-containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)


***

# emptyDir {}

_An emptyDir volume is first created when a Pod is assigned to a node, and exists as long as that Pod is running on that node. As the name says, the emptyDir volume is initially empty. All containers in the Pod can read and write the same files in the emptyDir volume, though that volume can be mounted at the same or different paths in each container. When a Pod is removed from a node for any reason, the data in the emptyDir is deleted permanently._

[pod.txt](https://github.com/oleksiy5/ckad/files/10372812/pod.txt)


_help_

[ephemeral-volumes](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/)

***

# container command and argument

[define-command-argument-container](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)

> command: ["echo"]
> 
> args: ["hi my ..."]

> command: ["/bin/sh"]
>
> args: ["-c", "while true; do echo hello; sleep 10;done"]


> sleep 1h

> data

> wget -o- <IP Address>

> wget -qO- <IP Address>

> echo "How are you" > file.log

> env

> printenv

> while true; do echo hello; sleep 10;done

> pwd

> cp fil1 file2

> cp -r dir1 dir2

> rm file

> rm -r dir1

> mkdir

> touch new_file

> ps

> kill

> ping

> history

> grep -i text

> grep -C 5 -i text

> curl IP

***

> Create a Pod with two containers, both with image busybox and command "echo hello; sleep 3600". Connect to the second container and run 'ls'.

`k run mypod --image=busybox --dry-run=client -oyaml -- sh -c "echo hello; sleep 3600" > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10378697/pod.txt)

`k describe pod mypod | grep -C 2 -i 'Container ID'`

`k exec mypod -c mypod2 -it -- ls`

> or

`k exec mypod -c mypod2 -it -- sh`

***

> Create a pod with an nginx container exposed on port 80. Add a busybox init container which downloads a page using "wget -O /work-dir/index.html http://neverssl.com/online". Make a volume of type emptyDir and mount it in both containers. For the nginx container, mount it on "/usr/share/nginx/html" and for the initcontainer, mount it on "/work-dir". When done, get the IP of the created pod and create a busybox pod and run "wget -O- IP".

`k run nginx --image=nginx --port=80 --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10378753/pod.txt)

`wget -O- <ip>`

_help_

[emptyDir voluem](https://kubernetes.io/docs/concepts/storage/volumes/)


***

# node selectors, node affinities

> Pod scheduling is one of the most important aspects of Kubernetes cluster management. Kubernetes scheduling is the process of selecting a suitable node to run pods. To understand Kubernetes node affinity, you first need to understand the basics of Kubernetes scheduling created to automate the process of pod placement. [Kube-scheduler](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/) is the default scheduler in K8s, but administrators [can use custom schedulers](https://www.cncf.io/blog/2020/08/10/why-the-kubernetes-scheduler-is-not-enough-for-your-ai-workloads/), too. The most basic approach to scheduling is through the nodeSelector available in Kubernetes since version 1.0. With nodeSelector, users can define label-key value pairs in nodes and use these labels to match when scheduling pods.

> You can specify the nodeSelector in the PodSpec using a key-value pair. If the key-value pair matches exactly the label defined in the node, the pod will get matched to the specific node. You can use the following command to add labels to the nodes.

`kubectl label nodes <node-name> <key>=<value>`

> Using the nodeSelector is the recommended way to match pods with nodes for simple use cases in small Kubernetes clusters. However, this method quickly becomes inadequate to facilitate complex use cases and larger K8s clusters. With Kubernetes affinity, administrators gain greater control over the pod scheduling process.

>There are two types of affinity: Kubernetes node affinity and Kubernetes pod affinity. Node affinity attracts pods to nodes, and pod affinity attracts pods to pods.

> Both node affinity and pod affinity can set required and preferred rules that act as hard and soft rules. You can configure these rules with the following fields in a pod manifest:

>    requiredDuringSchedulingIgnoredDuringExecution
>    preferredDuringSchedulingIgnoredDuringExecution

> These rules are valid for both node and pod affinity and can be configured using the respective affinity fields. Below are example rules to demonstrate this configuration method.

***

> Create 3 pods with names nginx1,nginx2,nginx3. All of them should have the label app=v1

`k run nginx1 --image=nginx --labels=app=v1`

`k run nginx2 --image=nginx --labels=app=v1`

`k run nginx3 --image=nginx --labels=app=v1`


***

> Show all labels of the pods

`k get po --show-labels`

***

> Change the labels of pod 'nginx2' to be app=v2

`k label --overwrite po/nginx2 app=v2`

***

> Get the label 'app' for the pods (show a column with APP labels)

`k get po -L app`

or

`k get po -label-columns=app`

***

> Get only the 'app=v2' pods

`k get po --selector app=v2`

***

> Add a new label tier=web to all pods having 'app=v2' or 'app=v1' labels

`k label po -l "app in (v1, v2)" tire=web`

***

> Add an annotation 'owner: marketing' to all pods having 'app=v2' label

`k annotate po --selector=app=v2 owner=marketing`

`k describe po --selector=app=v2 | grep -i owner`

***

> Remove the 'app' label from the pods we created before

`k label po nginx{1..3} app-`

***

> Create a pod that will be deployed to a Node that has the label 'accelerator=nvidia-tesla-p100'

`kubectl label nodes <your-node-name> accelerator=nvidia-tesla-p100`

`kubectl get nodes --show-labels`

[pod.txt](https://github.com/oleksiy5/ckad/files/10378994/pod.txt)

***

> Annotate pods nginx1, nginx2, nginx3 with "description='my description'" value

`k annotate po nginx{1..3} description='my description'`

`k describe po nginx{1..3} | grep -i  description`

***

> Check the annotations for pod nginx1 nginx2 nginx3

`k describe po nginx{1..3} | grep -i  description`

***

> Remove the annotations for these three pods

`k annotate po nginx{1..3} description-`

`k describe po nginx{1..3} | grep -i  description`

***

> Remove these pods to have a clean state in your cluster

`k delete po nginx{1..3}`

# deployment

> Create a deployment with image nginx:1.18.0, called nginx, having 2 replicas, defining port 80 as the port that this container exposes (don't create a service for this deployment)

`k create deployment nginx --image=nginx:1.18.0 --port=80 --replicas=2`

> View the YAML of this deployment

`k get deployments.apps/nginx -oyaml`

> View the YAML of the replica set that was created by this deployment

`k get rs -oyaml`

> Get the YAML for one of the pods

`k get po -oyaml`

> Check how the deployment rollout is going

'k rollout status deployment/nginx'

> Update the nginx image to nginx:1.19.8

`k describe deployments.apps/nginx | grep -C 4 -i container`

`k set image deploy/nginx nginx=nginx:1.19.8`

> Check the rollout history and confirm that the replicas are OK

`k rollout history deployment/nginx`

> Undo the latest rollout and verify that new pods have the old image (nginx:1.18.0)

`k rollout undo deployment nginx`

`k describe deployments.apps/nginx | grep -C 4 -i container`

> Do an on purpose update of the deployment with a wrong image nginx:1.91

`k set image deploy/nginx nginx=nginx:1.91`

> Verify that something's wrong with the rollout

`k rollout status deployment nginx`

> Return the deployment to the second revision (number 2) and verify the image is nginx:1.19.8

`k rollout undo deployment nginx --to-revision=2`

`k describe deployments.apps/nginx | grep -C 4 -i container`

> Check the details of the fourth revision (number 4)

`k rollout history deployment nginx --revision=4`

> Scale the deployment to 5 replicas

`k scale deployment nginx --replicas=4`

> Autoscale the deployment, pods between 5 and 10, targetting CPU utilization at 80%

`k autoscale deployment/nginx --max=10 --min=5 --cpu-percent=80`

`k get hpa nginx`

> Pause the rollout of the deployment

`k rollout pause deployment/nginx`

> Update the image to nginx:1.19.9 and check that there's nothing going on, since we paused the rollout

`k set image deploy/nginx nginx=nginx:1.19.9`

`k rollout history deployment nginx`

> Resume the rollout and check that the nginx:1.19.9 image has been applied

`k rollout resume deployment nginx`

`k rollout history deployment nginx`

> Delete the deployment and the horizontal pod autoscaler you created

`k delete deploy/nginx hpa/nginx`

***

# canary deployment

> When you add the canary deployment to a Kubernetes cluster, it is managed by a service through selectors and labels. The service routes traffic to the pods that have the specified label. This allows you to add or remove deployments easily. The amount of traffic that the canary gets corresponds to the number of pods it spins up. In most cases, you start by routing a smaller percentage of traffic to the canary and increase the number over time.

> Implement canary deployment by running two instances of nginx marked as version=v1 and version=v2 so that the load is balanced at 75%-25% ratio

[dep1.txt](https://github.com/oleksiy5/ckad/files/10381069/dep1.txt)

[dep2.txt](https://github.com/oleksiy5/ckad/files/10381090/dep2.txt)

`k expose deployment dep1 --dry-run=client -oyaml > svc.txt`

[svc.txt](https://github.com/oleksiy5/ckad/files/10381178/svc.txt)

`while sleep 1; do curl <svc ip>; done`

***

# jobs

> Create a job named pi with image perl:5.34 that runs the command with arguments "perl -Mbignum=bpi -wle 'print bpi(2000)'"

`k create job pi --image=perl:5.34 -- perl -Mbignum=bpi -wle 'print bpi(2000)'`


> Wait till it's done, get the output

`k logs <pod name>`


> Create a job with the image busybox that executes the command 'echo hello;sleep 30;echo world'

`k create job busybox --image=busybox  -- sh -c 'echo hello;sleep 30;echo world'`


> Follow the logs for the pod (you'll wait for 30 seconds)

`k create job busybox --image=busybox  -- sh -c 'echo hello;sleep 30;echo world'`


> See the status of the job, describe it and see the logs

`k logs busybox-4hfp6 -f`


> Delete the job

`k delete job busybox`


> Create a job but ensure that it will be automatically terminated by kubernetes if it takes more than 30 seconds to execute

`k create job busybox --image=busybox --dry-run=client -oyaml -- sh -c 'while true; do echo hello; sleep 10; done' > job.txt`

`# Add job.spec.activeDeadlineSeconds=30`

[job.txt](https://github.com/oleksiy5/ckad/files/10381642/job.txt)



> Create the same job, make it run 5 times, one after the other. Verify its status and delete it

`k create job busybox --image=busybox --dry-run=client -oyaml -- sh -c 'while true; do echo hello; sleep 10; done' > job.txt`

`#Add job.spec.completions=5`

[job.txt](https://github.com/oleksiy5/ckad/files/10381698/job.txt)

> Create the same job, but make it run 5 parallel times

[job.txt](https://github.com/oleksiy5/ckad/files/10381715/job.txt)

***

# Cron Job

> Create a cron job with image busybox that runs on a schedule of "*/1 * * * *" and writes 'date; echo Hello from the Kubernetes cluster' to standard output

`k create cronjob myjob --image=busybox --schedule="*/1 * * * *" -- sh -c 'date; echo Hello from the Kubernetes cluster'`

> See its logs and delete it

`k logs <pod> <container>`

`k delete cj myjob`

> Create the same cron job again, and watch the status. Once it ran, check which job ran by the created cron job. Check the log, and delete the cron job

`kubectl get cj`

`kubectl get jobs --w`

`kubectl get po --show-labels`

`kubectl logs <pod name>`

`kubectl delete cj busybox`

> Create a cron job with image busybox that runs every minute and writes 'date; echo Hello from the Kubernetes cluster' to standard output. The cron job should be terminated if it takes more than 17 seconds to start execution after its scheduled time (i.e. the job missed its scheduled time).

`k create cronjob bb --image=busybox --image=busybox --schedule="*/1 * * * *" --dry-run=client -oyaml  -- sh -c "date; echo 'Hello from the Kubernetes cluster'" > cj.txt`

`k explain cronjob.spec.startingDeadlineSeconds`

[cj.txt](https://github.com/oleksiy5/ckad/files/10388668/cj.txt)


> Create a cron job with image busybox that runs every minute and writes 'date; echo Hello from the Kubernetes cluster' to standard output. The cron job should be terminated if it successfully starts but takes more than 12 seconds to complete execution.

`k create cronjob bb2 --image=busybox --image=busybox --schedule="* * * * *" --dry-run=client -oyaml  -- sh -c "date; echo 'Hello from the Kubernetes cluster'" > cj.txt`

`k explain cronjob.spec.jobTemplate.spec.activeDeadlineSeconds`

[cj.txt](https://github.com/oleksiy5/ckad/files/10388698/cj.txt)

> 
https://github.com/dgkanatsios/CKAD-exercises/blob/main/c.pod_design.md << todo exercises from this


https://www.educba.com/kubernetes-emptydir/ <<emptyDit NEXT
to do << below scren doing it based on training

https://medium.com/bb-tutorials-and-thoughts/practice-enough-with-these-questions-for-the-ckad-exam-2f42d1228552 

https://github.com/dgkanatsios/CKAD-exercises

https://skillcertpro.com/product/certified-kubernetes-application-developer-ckad-exam-questions/ 


