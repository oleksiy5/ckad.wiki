# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

First, you would create a Role that defines the set of actions that can be performed on a specific resource. For example, you might create a Role named pod-reader that allows users to view, but not modify, pods in the default namespace:

[role.txt](https://github.com/oleksiy5/ckad/files/10507239/role.txt)

Next, you would create a RoleBinding that binds the Role to a specific user or group of users. For example, you might create a RoleBinding named read-pods that binds the pod-reader role to the developers group:

`k create serviceaccount my`

[rolebinding.txt](https://github.com/oleksiy5/ckad/files/10507536/rolebinding.txt)


[pp.txt](https://github.com/oleksiy5/ckad/files/10507592/pp.txt)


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