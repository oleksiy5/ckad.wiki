
# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

How do you configure a pod to run on specific nodes in a cluster?

_based on **nodeName**_ [p.txt](https://github.com/oleksiy5/ckad/files/10515323/p.txt)

_based on **nodeAffinity**_ [p.txt](https://github.com/oleksiy5/ckad/files/10517885/p.txt)

_based on **podAffinity**_ [p.txt](https://github.com/oleksiy5/ckad/files/10518197/p.txt)


> PodAffinity is used to specify that a pod should be scheduled on the same node as other specified pods. This is useful when you want to co-locate pods that are part of the same service or application, for example, a pod that runs a database and a pod that runs a service that uses the database.

_based on antiAffinity_ 

> On the other hand, PodAntiAffinity is used to specify that a pod should not be scheduled on the same node as other specified pods. This is useful when you want to ensure that pods are spread out across the cluster for fault tolerance, or to avoid having too many pods on the same node.

_explain_



[assign-pod-node](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)




***

How do you set resource limits for a pod?

***

What is the difference between a Deployment and a ReplicationController in terms of scheduling?

***

How do you configure a pod to run on a specific node based on labels?

***

How do you configure a pod to run on a specific node based on taints?

***

What is the difference between a Pod and a Job in terms of scheduling?

***

How do you configure a pod to run on a specific node based on node affinity?

***

How do you configure pod anti-affinity to ensure pods are not scheduled on the same node?

***

How do you configure a pod to run on a specific node based on node selector?

***

How do you configure a pod to run on a specific node based on tolerations?

***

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