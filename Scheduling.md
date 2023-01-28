
# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

1. How do you configure a pod to run on specific nodes in a cluster?
1. How do you configure a pod to run on a specific node based on node affinity?
1. How do you configure pod anti-affinity to ensure pods are not scheduled on the same node?
1. How do you configure a pod to run on a specific node based on node selector?

_based on **nodeName**_ [p.txt](https://github.com/oleksiy5/ckad/files/10515323/p.txt)

_based on **nodeAffinity**_ [p.txt](https://github.com/oleksiy5/ckad/files/10517885/p.txt)

_based on **podAffinity**_ [p.txt](https://github.com/oleksiy5/ckad/files/10518197/p.txt)

_based on **podAntiAffinity**_ [p.txt](https://github.com/oleksiy5/ckad/files/10518455/p.txt) 

_explain_ [assign-pod-node](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)

***

1. How do you configure a pod to run on a specific node based on taints?
1. How do you configure a pod to run on a specific node based on tolerations?

`kubectl taint nodes ubuntu key1=value1:NoSchedule`

`k describe nodes ubuntu | grep -i taints`

[p.txt](https://github.com/oleksiy5/ckad/files/10518550/p.txt)

or

[p2.txt](https://github.com/oleksiy5/ckad/files/10518552/p2.txt)

_explain_ [taint-and-toleration](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

***

How do you configure a pod to run on a specific node based on labels?

`k explain pod.spec.nodeSelector`

`k label node/ubuntu app=db`

[p.txt](https://github.com/oleksiy5/ckad/files/10518662/p.txt)

_explain_ (assign-pod-node)[https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/]

***

How do you set resource limits for a pod?

`k run p01 --image=nginx`

`kubectl set resources pod/p01 -c=p01 --limits=cpu=200m,memory=512Mi`

_explain_

> In Kubernetes, resource limits for a pod can be set using the resources field in the pod's configuration file. The resources field takes a limits and requests subfield, which can be used to specify the maximum and minimum resources that the pod is allowed to consume.

>     resources:
>       limits:
>         cpu: "1"
>         memory: "512Mi"
>       requests:
>         cpu: "0.5"
>         memory: "256Mi"

or

>       kubectl set resources <pod-name> --limits=cpu=1,memory=512Mi

***

What is the difference between a Deployment and a ReplicationController in terms of scheduling?

> A Deployment and a ReplicationController in Kubernetes both manage the scheduling and scaling of pods, but they have some important differences in how they accomplish this.

> A ReplicationController (RC) is a basic building block for scaling in Kubernetes. It ensures that a specified number of replicas of a pod are running at all times. If a pod goes down, the ReplicationController will automatically create a new one to replace it. However, it does not provide any automatic roll-out and roll-back capabilities.

> A Deployment, on the other hand, is a higher-level abstraction that builds on top of ReplicationController. It provides additional functionality for rolling out and rolling back changes to pods, such as updating the image of the pod or changing the configuration. It also provides declarative updates, means you can describe the desired state in the deployment yaml and it will make sure that the current state matches the desired state.

> In terms of scheduling, a Deployment is more advanced than a ReplicationController. A Deployment allows you to perform rolling updates and rollbacks, and it also allows you to define various update strategies, such as blue-green or canary deployments.

> In short, RC is great for simple scaling needs and Deployment is recommended when you need more advanced deployment capabilities.

***

What is the difference between a Pod and a Job in terms of scheduling?

> A Pod is the smallest and simplest unit in the Kubernetes object model. A pod represents a single process or container running on a node. A pod can contain one or more containers, and all containers in a pod share the same network namespace and storage. Pods are scheduled by the Kubernetes scheduler, which assigns them to nodes based on the available resources and constraints. Pods are intended for long-running processes, and they are not intended to terminate.

> A Job, on the other hand, is a higher-level abstraction that is used to run a specific number of pods to completion. A Job ensures that a specified number of replicas of a pod completes successfully. A Job is intended for short-lived and fault-tolerant workloads. Once the specified number of replicas completes successfully, the Job is completed and no more replicas will be created, even if one or more of the replicas fail.

> In summary, Pods are intended for long-running processes, while Jobs are intended for short-lived and fault-tolerant workloads. Pods are scheduled by the Kubernetes scheduler, while Jobs are scheduled by the Kubernetes controller manager. Jobs are intended to run to completion and will create a specified number of replicas of a pod. Once the replicas complete successfully, the Job is completed and no more replicas will be created.

***
