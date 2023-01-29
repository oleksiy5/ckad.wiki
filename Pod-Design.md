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

How would you design a pod that can be deployed on multiple nodes, and ensure that it is highly available?

< problem sanity affinity doesn't work

***

How would you design a pod that can be accessed from outside the cluster, and ensure that it is secure?

***

How would you design a pod that can handle data storage, and ensure that data is not lost if a pod crashes or is deleted?

***

How would you design a pod that uses multiple containers, and ensure that they are able to communicate with each other effectively?

***

How would you design a pod that can handle multiple versions of the same application, and ensure that the correct version is running at all times?

***

How would you design a pod that can handle rolling updates, and ensure that the update process is smooth and does not result in any service disruptions?

***
    
How would you design a pod that can handle different types of traffic, such as web traffic and background job traffic?

    How would you design a pod that can handle multiple environments, such as development, staging, and production?

    How would you design a pod that can handle multiple languages, such as Java and Python?

    How would you design a pod that can handle multiple services, such as a web service and a database service?

    How would you design a pod that can handle multiple data stores, such as a relational database and a NoSQL database?

    How would you design a pod that can handle multiple security requirements, such as authentication and encryption?

    How would you design a pod that can handle multiple scaling requirements, such as horizontal and vertical scaling?

    How would you design a pod that can handle multiple load balancing requirements, such as internal and external load balancing?

    How would you design a pod that can handle multiple deployment requirements, such as blue-green deployment and canary deployment?

    How would you design a pod that can handle multiple monitoring requirements, such as log monitoring, metric monitoring, and health monitoring?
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