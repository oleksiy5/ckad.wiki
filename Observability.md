
# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

1. Create a deployment for a simple application (e.g. a web server) in a Kubernetes cluster.
1. Configure liveness probe using http endpoint for the application.

`k create deployment web --image=nginx`

[web.txt](https://github.com/oleksiy5/ckad/files/10525276/web.txt)

***

Test the liveness probe by making requests to the application and monitoring the Pod's status using kubectl.

    Create a readiness probe using http endpoint for the application.

    Test the readiness probe by making requests to the application and monitoring the Pod's status using kubectl.

    Create a deployment that automatically restarts the container if the liveness probe fails.

    Create an alert in Prometheus and Grafana for specific health check results and test how they work.

    Use kubectl to check the status of the application, its pods, and its replicas, and troubleshoot any issues that arise.

    Create a custom health check for external resources and use it to take action on the application.

    Create a readiness and liveness probe using command or exec.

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