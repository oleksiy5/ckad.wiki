
# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

![cksg_0101](https://user-images.githubusercontent.com/17309300/215654201-86db0e15-21c0-4878-8bac-21598fae3922.png)

***

### Liveness Vs Readiness

> Liveness and readiness probes are two types of health checks in Kubernetes that are used to determine the state of a Pod.

> A liveness probe is used to determine whether the application inside a Pod is running and responsive. If the liveness probe fails, Kubernetes will consider the Pod to be "unhealthy" and will take action to bring it back to a healthy state, such as restarting the container. Liveness probes are typically used to detect and recover from scenarios where an application has become "stuck" or unresponsive.

> A readiness probe is used to determine whether the application inside a Pod is ready to handle requests. If the readiness probe fails, Kubernetes will consider the Pod to be "not ready" and will temporarily stop routing traffic to it. Readiness probes are typically used to detect and recover from scenarios where an application is still starting up, initializing, or performing a task that causes it to be temporarily unable to handle requests.

> Both liveness and readiness probes can be configured using HTTP or TCP requests, or by running a command inside the container. You can configure both probes to use different endpoints, or to use the same endpoint with different parameters.

> In general, Liveness probe is used to check if the container is running and healthy. If it is not running Kubernetes will restart the container. While readiness probe is used to check if the container is ready to serve traffic. If it is not ready, traffic will be blocked to that container.

***

1. Create a deployment for a simple application (e.g. a web server) in a Kubernetes cluster.
1. Configure liveness probe using http endpoint for the application.

`k create deployment web --image=nginx`

[web.txt](https://github.com/oleksiy5/ckad/files/10525276/web.txt)

***

Create a readiness probe using http endpoint for the application.

[web.txt](https://github.com/oleksiy5/ckad/files/10525297/web.txt)


***

Create a deployment that automatically restarts the container if the liveness probe fails.

[web.txt](https://github.com/oleksiy5/ckad/files/10525305/web.txt)

***

Create a readiness and liveness probe using command or exec.

[web.txt](https://github.com/oleksiy5/ckad/files/10525485/web.txt)

***

Define a new pod named `web` with the image `nginx`, port `80`.  Add startup probe of `httpGet`.

For the container, declare a readiness probe of type httpGet. Wait `5`s before checking for the first time.

For the container declare a liveness probe of type `httpGet`. Verify the root context endpoint can be called. Wait `10s` before checking for the first time. The probe should run the check every `30`s.

Create the pod and follow the lifecycle phases of the pod during the process.

Inspect the runtime details of the probes of the pod.

Retrieve the metric details of the probes of the pod.

Retrieve the metrics of the Pod (CPU/memory) from the metrics server.

Create a pod named `custom-cmd` with the image `busybox`. The container should run the command top-analyzer with the command-line flag --all. 

Inspect the status. How would you troubleshoot the pod to identify the root cause of the failure?

[p.txt](https://github.com/oleksiy5/ckad/files/10593855/p.txt)

`k describe po/web | grep -i -C 4 liveness:`

_startupProbe_

> Thanks to the startup probe, the application will have a maximum of 5 minutes (30 * 10 = 300s) to finish its startup. Once the startup probe has succeeded once, the liveness probe takes over to provide a fast response to container deadlocks. If the startup probe never succeeds, the container is killed after 300s and subject to the pod's restartPolicy.




***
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