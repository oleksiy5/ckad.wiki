# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

![cksg_0101](https://user-images.githubusercontent.com/17309300/215654201-86db0e15-21c0-4878-8bac-21598fae3922.png)


***

How would you design a pod that can automatically scale up or down based on the number of requests it receives?

[d.txt](https://github.com/oleksiy5/ckad/files/10526952/d.txt)

`k autoscale deployment d --min=1 --max=100 --cpu-percent=80`

***

How would you design a pod that can automatically recover from a failure, such as a container crash?

[d.txt](https://github.com/oleksiy5/ckad/files/10526964/d.txt)


***

How would you ensure that your pods are maintainable, and can be easily updated or replaced?

`k run p --image=nginx:1.16.0`

`k set image pod/p p=nginx:1.17.0`

***

How would you design a pod that can handle traffic bursts, and prevent excessive resource usage?

`k create deployment p2 --image=nginx`

`k autoscale deployment/p2 --max=5 --cpu-percent=70`

`k get hpa`


***

How would you design a pod that can handle data storage, and ensure that data is not lost if a pod crashes or is deleted?

[pv-pvc-pod.txt](https://github.com/oleksiy5/ckad/files/10529012/pv-pvc-pod.txt)

***

How would you design a pod that can handle multiple services, such as a `web service` and a `database service`?

> To design a pod that can handle multiple services, such as a web service and a database service, you can use a technique called `sidecar pattern`.
> Here are the steps to implement sidecar pattern:

> 1. Create two containers in the same pod, one for the web service and the other for the database service.
> 1. Use Kubernetes Services to expose the web and database service to the rest of the cluster.
> 1. Use Kubernetes ConfigMaps or Secrets to store the configuration data for the web and database service, and mount them as volumes in the respective containers.
> 1. In order to ensure that the two containers in the pod can communicate with each other, you can use localhost or the container's IP address.
> 1. Use Kubernetes Deployments or ReplicaSets to manage the pods that run the different services.

> By using sidecar pattern, you can easily manage and deploy different services as a single unit, while keeping the configuration separate and secure. It also allows you to manage the lifecycle of multiple services, as they will be deployed and scaled together.

> It's also important to keep monitoring the different services, and have a rollback strategy in case of an issue, and also to keep the data persistent. You can use Kubernetes Persistent Volume Claims (PVCs) to ensure data persistence for the database service, for example.

> Additionally, you can use Kubernetes network policies to restrict network traffic between the different services, to ensure security and isolation.

[sc.txt](https://github.com/oleksiy5/ckad/files/10531964/sc.txt)

`k exec -it web-db -c web-service -- cat /etc/nginx/conf.d/port`

***
Create a service account named `inspector` in the `dwx7eq` namespace. Then create a deployment named `calins` in the same namespace. Use the image `busybox:1.31.1` for the only pod container and pass the argument `sleep 24h` to the container.  Ste the number of replicas  to `1`. Lastly, make sure that the deployments' pod is use the `inspector` service account.

[setup.txt](https://github.com/oleksiy5/ckad/files/10535602/setup.txt)

`k describe po -n dwx7eq | grep -i "service account:"`

***

Create `ResourceQuota` with limit `pod=1`, try to upload two pods. Then increase pod limit to 2 and apply second pod.

[q.txt](https://github.com/oleksiy5/ckad/files/10542552/q.txt)

[p.txt](https://github.com/oleksiy5/ckad/files/10542551/p.txt)

[p2.txt](https://github.com/oleksiy5/ckad/files/10542550/p2.txt)

> Pod `resource quotas` refer to constraints placed on the amount of CPU and memory that a pod can consume in a Kubernetes cluster. These quotas are defined and enforced by the cluster administrator to ensure efficient resource utilization and to `prevent a single pod from monopolizing cluster resources`. The resource quota can be `set at the namespace level` and is `applied to all pods in that namespace`.

> In Kubernetes, a pod's resource "limit" and "request" define the amount of CPU and memory resources the pod is allowed to consume.

> 1. Limit: Specifies the maximum amount of CPU and memory resources a pod is allowed to consume. If the pod needs more resources, it will be terminated.
> 1. Request: Specifies the minimum amount of CPU and memory resources a pod requires to run. The scheduler will use this information to determine which node to place the pod on.

`k api-resources | grep -i quota`, `k get quota`

[resource-quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)

***

Create a `CronJob` named `show-date` that runs every minute and executes the shell command `echo "Current date: $(date)"`. Wath the jobs as they are being scheduled. Identify one of the pods that ran the `CronJob` and render the logs. Determine the number of successful executions the Cronjob will keep in its history. Delete the job.

[cj.txt](https://github.com/oleksiy5/ckad/files/10553007/cj.txt)

or

`kubectl create cronjob my-job --image=busybox --schedule="*/1 * * * *" --dry-run=client -oyaml -- echo "Current date: $(date)" > cj.txt`

![obraz](https://user-images.githubusercontent.com/17309300/215938134-1f0ec1ca-1148-46c2-9536-f543dd68233f.png)

![obraz](https://user-images.githubusercontent.com/17309300/215938444-70f22ff5-6c25-48a3-8d04-b7c7102d7b23.png)

***

K8s runs `init container` before the main container. In this question, the init container retrieves configuration files from a remote location and makes it available to the application running in the main container. The configuration files are shared through a volume mounted by both containers.

_v1: add config by command_ [p.txt](https://github.com/oleksiy5/ckad/files/10553326/p.txt)

_v2: config by ConfigMap_ [p.txt](https://github.com/oleksiy5/ckad/files/10556671/p.txt)
 
[configure-pod-initialization](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-initialization/)

***

Create a new `Service Account` named `backed-team`. Print out the Token for the service account in YAML format. Create a pod named `backend` that uses the image `nginx` and the identity `backend-team` for running process. Shell to the running container and print out the token of the service account.

`k create sa backed-team`

`k get sa backed-team -oyaml`

`k describe po | grep -i "service account:"`

[p.txt](https://github.com/oleksiy5/ckad/files/10564181/p.txt)

`k exec -it backend -- sh`

`cd /var/run/secrets/kubernetes.io/serviceaccount`

`cat token`

***

Create a deployment with the name `secretservice`. Use image `alpine`. Create a secret which two variables `username=trixie` and `password=mach5`. This variables should be added to the pod.

![obraz](https://user-images.githubusercontent.com/17309300/216215348-c427dbae-30f1-4ba0-9a5f-0ba8588595ad.png)

`kubectl create secret generic my-secret --from-literal=username=trixie --from-literal=password=mach5`

`k create deployment secretservice --image=alpine --dry-run=client -oyaml > d.txt`

[d_v1.txt](https://github.com/oleksiy5/ckad/files/10564265/d_v1.txt)

[d_v2.txt](https://github.com/oleksiy5/ckad/files/10564301/d_v2.txt)

`k exec -it secretservice-7ffdcdd967-6n7wj -- env | grep -C 2 -i username`

[d_v3.txt](https://github.com/oleksiy5/ckad/files/10564319/d_v3.txt)

`k logs secretservice-75dc65f97-st62p | grep -i user`

***

Create a pod named `secured` that uses the image `nginx`. Mount an `emptyDir` volume to the directory `data/app`. Files created on the volume should use the filesystem `group ID 3000`. Shell to the running and create a new file named `logs.txt` in the directory `data/app`. List the contents of the directory and write them down. 

[p.txt](https://github.com/oleksiy5/ckad/files/10564461/p.txt)

`k exec -it secured -- sh', 'touch /data/app/logs.txt'

`k exec -it secured -- ls /data/app -l`, `#-rw-r--r-- 1 root 3000 0 Feb  2 03:22 logs.txt`

***

Create `3` different pods with names of `web`, `bath` and `db` and use image of `nginx`. Declare labels for these pods as follows: 

/1/ web: `env=prod, tire=web`

/2/ batch: `env=prod, tire=batch`

/3/ db: `env=prod, tire=db`

Use labels selector to query for all production belong to `web` and `batch`. Remove the label `tire` from the `db` prod.

`k run web --image=nginx --labels=env=prod,tire=web`

`k run bath --image=nginx --labels=env=prod,tire=bath`

`k run db --image=nginx --labels=env=prod,tire=db`

`k get po --selector='env in (prod),tire in (web,bath)'`

`k label po/db tire-`

`k get po/db --show-labels`

***

Create a YAML manifest for pod named `complex-pod`. Tha main application container named `app` should use the image `nginx` and expose the container on port `80`. Modify the YAML manifest so that the pod defines an `init container` named `setup` that uses the image `busybox`. The init container runs the command `wget -O- google.com`. Create the pod from YAML manifest. Download the logs of the `init container`. You should see the output of the wget command. Open an interactive shell to the main container and run the `ls` command.  

[p.txt](https://github.com/oleksiy5/ckad/files/10564712/p.txt)

`k logs complex-pod -c setup`

`k exec -it complex-pod -c app -- ls`

***

Create a YAML manifest for a pod named `data-ex`. The main app container named `main-app`, `image=busybox`. The container runs a command the writes a new file every `30s` in an infinity loop in the directory `/var/app/data`. The filename follows the pattern `{counter++}-data.txt`. The variable counter is incremented every interval and starts with the value of `1`. Modify the YAML manifest by adding a sidecar named `sc`. The sidecar container use the image of `busybox` and runs a command that counts the number of files produced by the `main-app` container every `30s` in an infinity loop. The command writes the number of files to standard output.  Define a Volume of type `emptyDir` mount the path `/var/app/data` for both containers. Create the pod, tail the logs of the sidecar container.


[p.txt](https://github.com/oleksiy5/ckad/files/10575387/p.txt)

`while true; do ls -1 /var/app/data/ | wc -l; sleep 2; done`

`counter=1; while true; do filename="${counter}-data.txt";touch "/var/app/data/${filename}";counter=$((counter+1)) ; sleep 1; done`

***

Crate namespace `rus`.

Create pod named 'ru', `image=nginx:1.17.0`, `port=80`, pod should run in `rus` ns.

Save pod IP into file `ru_ip`.

Create a tmp pod `busybox`, execute `wget` on command on pod `ru`.

Save logs from pod `ru` on `ru_log` file and env variable `NGINX_VERSION`.

Create a YAML for pod named `loop`, that runs `busybox`. The container should run the command `for i in 1 2 3; do echo "Welcome $i times"; done`. Save status and logs those pod to file `loop`.

Edit the pod `loop` change command to run in an endless loop. Each iteration should echo `date`.

`k create ns rus`

`k -n rus run ru --image=nginx:1.17.0 --port=80`

`k -n rus get po -owide --no-headers  | awk '{print $6}' > ru_ip`

`k -n rus run -it tmp --image=busybox --rm -- sh`
 
`k -n rus logs ru > ru_log`

`k -n rus exec -it po/ru -- env | grep -i NGINX_VERSION > ru_log`

[p.txt](https://github.com/oleksiy5/ckad/files/10593772/p.txt)


***
https://www.youtube.com/watch?v=0-tjtenw5xI&list=PLfeid9nyFRy96tGhBXeSvHlSCEXyc4wwo&index=13
***

syllabus:

    Core Concepts: Understand the basic concepts of Kubernetes, including pods, services, and replication controllers.

    Configuration: Create and manage config maps and secrets.

    Multi-Container Pods: Understand how to use multi-container pods to deploy and manage multiple containers in a single pod.

    Observability: Monitor applications using Kubernetes built-in tools like logs, metrics, and health checks.

    Pod Design: Design and create pods that are scalable, resilient, and maintainable.

    Services & Networking: Understand how to create and manage services and network policies in Kubernetes.

    State Persistence: Understand how to use persistent volumes and persistent volume claims to store data in a Kubernetes cluster.

    Scheduling: Understand how to schedule pods and resources in a Kubernetes cluster.

    Security: Understand Kubernetes security best practices and how to secure a cluster.

ten punkt z security to do ...  

https://nahuelhernandez.com/blog/kubernetes_application_developer_certification_notes/