# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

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
    What are the requirements for the pod in terms of resources (e.g. CPU, memory, storage)?
    What are the dependencies between the services running within the pod?
    How will the pod be deployed and scaled in the cluster?
    How will the pod handle failures and self-healing?
    How will the pod handle networking and communication with other pods and services?
    How will the pod handle data persistence and data volumes?
    How will the pod handle security and access controls?
    How will the pod be monitored and logged?
    How will the pod handle multiple versions of the same application?
    How will the pod handle multiple environments such as development, staging, and production?
    How will the pod handle multiple services such as a web service and a database service?
    How the pod will handle the configuration of the services running inside the pod?
    How the pod will handle the rollback and upgrades of the services running inside the pod?
    How the pod will handle the scaling of the services running inside the pod?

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