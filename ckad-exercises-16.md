# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

https://kubernetes.courselabs.co/

***

# Running Replicas on Every Node with DaemonSets

Most Pod controllers let the Kubernetes scheduler work out which node should run a Pod. DaemonSets are different - they run exactly one Pod on every node.

They're for workloads where you want high-availabilty across multiple nodes, but you don't need high levels of scale. Or where the app needs to work with each node, e.g. collecting logs.

Deployments are better suited to most apps and DaemonSets are less common, but you will see them used and they're not complex to work with.

[ds.txt](https://github.com/oleksiy5/ckad/files/10430911/ds.txt)

`k get daemonset -o wide`

`k exec -it daemonset/nginx -- sh`

`k get po -oyaml | grep -i image`

`k set image daemonset/nginx nginx=nginx`

[daemonset](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)

[daemonset.yaml](https://k8s.io/examples/controllers/daemonset.yaml)

[lab](https://kubernetes.courselabs.co/labs/daemonsets/)

# ...


