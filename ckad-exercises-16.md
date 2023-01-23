# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***
***
https://www.google.com/search?client=firefox-b-d&tbm=vid&sxsrf=AJOqlzXL7pVmlL6h7mce0_9-Mkp8JL3p1A:1674097211123&q=ckad+exam+simulator&sa=X&ved=2ahUKEwjipdqM0tL8AhWxgv0HHTZ_C2MQ8ccDegQIMxAD&biw=1280&bih=616&dpr=1.5#fpstate=ive&vld=cid:f73dda98,vid:uUUwvPUcTBg

https://www.google.com/search?client=firefox-b-d&tbm=vid&sxsrf=AJOqlzUUeVUpGEbOykAW_q-SehGv62KgGQ:1673948785395&q=helm+ckad+exam+questions&sa=X&ved=2ahUKEwi05-aVqc78AhVK4qQKHV_kAToQ8ccDegQIDRAD&biw=1280&bih=593&dpr=1.5#fpstate=ive&vld=cid:b55ae257,vid:xySXLeVjtI0

https://www.youtube.com/watch?v=xySXLeVjtI0

https://kubernetes.courselabs.co/

***

# exercises

***

How would you configure network policies to restrict communication between pods in a namespace?

[np.txt](https://github.com/oleksiy5/ckad/files/10471524/np.txt)


***

How would you configure a Kubernetes service to use a load balancer?

`k run ng --image=nginx`

`k expose pod ng --name=lb --type=LoadBalancer --port=80`

***

How would you configure a Kubernetes service to use a specific port?

_setup_

[ng1.txt](https://github.com/oleksiy5/ckad/files/10478820/ng1.txt)

_find svc ip_

_check on with port it listen_

_change listening port on 8099_

***

How would you configure a Kubernetes service to use a NodePort?

_setup_

[ng.txt](https://github.com/oleksiy5/ckad/files/10479117/ng.txt)

_solution_

[np.txt](https://github.com/oleksiy5/ckad/files/10479120/np.txt)

_check_

`k get nodes -o wide`

`#get ip`

`# in browser http://<ip>:30007 you should see nginx page`

***

How would you troubleshoot a connection issue between a pod and a service?

_setup_

[ng1.txt](https://github.com/oleksiy5/ckad/files/10479462/ng1.txt)

`k get svc`

`curl <ip svc>:<port>`

`k get po -oyaml | grep -i port`

`k get svc ng1 -oyaml | grep -i targetport`

`k edit svc ng1`, `# set targetPort on 80`

`curl <ip svc>:<port>`, `# should work`

***

How would you configure a Kubernetes service to use a ClusterIP?

_setup_

[ng1.txt](https://github.com/oleksiy5/ckad/files/10479517/ng1.txt)

_solution_

`k expose deployment ng1`

_check_

`k get svc ng1`

`curl <svc ip>:port`


***

How would you configure a pod to use a specific network interface?

***



***
Create a ConfigMap named "web-app-config" with two key-value pairs: "username" and "password". You can create it by using the command kubectl create configmap web-app-config --from-literal=username=myuser --from-literal=password=mypassword.

`k create configmap web-app-config --from-literal=username=myuser --from-literal=password=mypassword`

Create a Secret named "web-app-secret" with two key-value pairs: "username" and "password". The values for "username" and "password" should be stored as base64 encoded. You can create it by using the command kubectl create secret generic web-app-secret --from-literal=username=$(echo -n "myuser" | base64) --from-literal=password=$(echo -n "mypassword" | base64)

`k create secret generic web-app-secret --from-literal=user=$(echo -n "myuser" | base64) --from-literal=password=$(echo -n "mypassword"| base64)`

Create a Pod named "web-app-pod" that uses an image of your choice and runs a simple command such as "sleep infinity". You can use the command kubectl create -f pod.yaml where pod.yaml is the yaml file that defines the pod resource with the image and command you want to use.

In the pod.yaml file, add the following under the spec section:
1. Update the pod by using the command kubectl apply -f pod.yaml
1. Verify that the ConfigMap and Secret are correctly attached to the Pod by using the command kubectl describe pod web-app-pod
1. Verify that the pod is able to access the ConfigMap and Secret data by using the command kubectl exec -it web-app-pod -- bash and then running echo $username and echo $password inside the pod.

[p.txt](https://github.com/oleksiy5/ckad/files/10471469/p.txt)

***

You have been asked to create a Kubernetes Deployment that will run a containerized web application. The Deployment should have the following requirements:
1. 3 replicas of the container
1. The container should run on ports 80
1. The container should be pulled from a private registry
1. The container should have a liveness probe on port 80
1. The container should have a readiness probe on port 80

Write the YAML file for the Deployment that meets these requirements.

`k create deployment ng --image=nginx --port=80 --replicas=3 --dry-run=client -oyaml > d.txt`

[d.txt](https://github.com/oleksiy5/ckad/files/10471368/d.txt)

***

You have been asked to create a Kubernetes Service that will load balance traffic to a set of Pods running a web application. The Service should have the following requirements:

1. It should be a ClusterIP type service
1. It should listen on port 80
1. It should target Pods with the label "app=mywebapp"
1. It should have a session affinity configuration to route client requests to the same Pod for a period of 60 minutes

Write the YAML file for the Service that meets these requirements.

`k run ng --image=nginx --port=80 --labels=app=mywebapp`

[s.txt](https://github.com/oleksiy5/ckad/files/10471398/s.txt)


***

You have been asked to create a Kubernetes ConfigMap that will store the configuration for a web application. The ConfigMap should have the following requirements:
1. It should have two key-value pairs: "username" and "password"
1. The values for "username" and "password" should be stored as plain text
1. It should be created from a file named "config.txt" that is located in the local directory

Write the command to create the ConfigMap using kubectl that meets these requirements."

`k create configmap mycfg --from-file=config.txt`

***

"You have been asked to create a Kubernetes Secret that will store the sensitive information for a web application. The Secret should have the following requirements:

1. It should have two key-value pairs: "username" and "password"
1. The values for "username" and "password" should be stored as base64 encoded
1. It should be created from a file named "secret.txt" that is located in the local directory

Write the command to create the Secret using kubectl that meets these requirements.

`k create secret generic mysec --from-file=secret.txt`

***


> Use context `k config use-context default`.
> Write a command into `cluster_events.sh` which shows the latest events in the in the whole cluster, order by time. Use `kubectl` for it.
> Now kill the `kube-proxy` pod running on node `ubuntu` and write the events this caused into `pod_kill.log`.
> Finaly kill the containered container of the `kube-proxy` pod on node `ubuntu` and write the events into `container_kill.log`
> Do you noticed differences in the events both actions caused?

`echo 'kubectl get events -A --sort-by=.metadata.creationTimestamp' > cluster_events.sh`

[cluster_events.txt](https://github.com/oleksiy5/ckad/files/10462972/cluster_events.txt)

`bash cluster_events.txt > pod_kill.log`

> Create a single pod of image `httpd:2.4.41-alpine` in ns `default`. The pod should be named `pod1` and the container should be named `pod1-c`. This pod should only be scheduled on a `master node`, do not add any labels any nodes. 

`k get nodes`

`k explain pod --recursive | grep -i node`

[p.txt](https://github.com/oleksiy5/ckad/files/10453260/p.txt)

> Create a single pod names `ready-if-service-rady` of image `nginx:1.16.1-alpine`. Configure a `LivenessProbe` which simply runs `true`. Also configure a `ReadinessProbe` which does check it the url `http://service-am-i-ready:80` is reachable, you can use `wget -T2 -O- http://service-am-i-ready:80` for this. Start the pod and confirm it isn't ready because of the `ReadinessProbe`. 
> Create a second pod named `am-i-ready` of image `nginx:1.16.1-alpine` which label `id: cross-server-ready`. The already existing service `service-am-i-ready` should now have that second pod as endpoint. 
> Now the first pod should be in a ready state, confirm that. 

`k run ready-if-service-rady --image=nginx:1.16.1-alpine --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10453627/p.txt)

`k run  am-i-ready --image=nginx:1.16.1-alpine --labels=id=cross-server-read`

or

[p2.txt](https://github.com/oleksiy5/ckad/files/10453561/p2.txt)

`k expose po/am-i-ready --name=service-am-i-ready --port=80`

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

# Modelling Stability with StatefulSets

Kubernetes is a dynamic platform where objects are usually created in parallel and with random names. That's what happens with Pods when you create a Deployment, and it's a pattern which scales well.

But some apps need a stable environment, where objects are created in a known order with fixed names. Think of a replicated system like a message queue or a database - there's often a primary node and multiple secondaries. The secondaries depend on the primary starting first and they need to know how to find it so they can sync data. That's where you use a [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/).

StatefulSets are Pod controllers which can create multiple replicas in a stable environment. Replicas have known names, start consecutively and are individually addressable within the cluster.

[statefulset.txt](https://github.com/oleksiy5/ckad/files/10431120/statefulset.txt)

[lab](https://kubernetes.courselabs.co/labs/statefulsets/)

# Packaging and Deploying Apps with Helm

Helm adds a templating language on top of the standard Kubernetes YAML. You turn your object specs into templates with variables for values which need to change between releases or environments - like the image tag to use, or the number of replicas. Helm has its own CLI which you use to install and upgrade apps, but the deployed objects are standard Kubernetes resources you can manage with Kubectl.

Application packages in Helm are called charts, and you can install a chart from a local folder, a compressed archive, or from a remote chart repository (similar to Docker Hub, but for apps). Charts just contain the YAML templates so they're small downloads - container images are still pulled from the image registry.

`curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash`

`export KUBECONFIG=/etc/rancher/k3s/k3s.yaml`

`helm repo add bitnami https://charts.bitnami.com/bitnami`

`helm search repo bitnami`

`helm repo update`

`helm install bitnami/mysql --generate-name`

> Add the bitnami respository search a Chart repo Install a helm chart.

`helm repo add bitnami https://charts.bitnami.com/bitnami`

> Add the bitnami repository search a Chart repo Install a helm chart.

`helm repo list`

`helm search repo drupal`

`helm search repo drupal --versions`

`helm install devesite bitnami/drupal`

> List the installations

`helm list`

`helm list -A`

> Upgrade an installation

`helm install ng bitnami/nginx-intel --version 2.0.7`

`k describe deployments.apps | grep -i image:`

`helm list`

> Upgrade a release. You will first install a new chart and then upgrade it to a more recent chart version.

`helm list`

`helm search repo bitnami/nginx-intel --versions`

`helm upgrade ng bitnami/nginx-intel --version 2.1.15`

`helm list`

> Create a new release named ng2 of chart bitnami/apache.. make sure it has 2 replicas.

`helm show values bitnami/apache | grep repl`

`helm install ng2 bitnami/apache --set replicaCount=2`

> Delete the installation

`helm uninstall`

[helm cli](https://helm.sh/docs/helm/helm/)

to do create my won chart and packages

[quickstart](https://helm.sh/docs/intro/quickstart/)

[lab](https://kubernetes.courselabs.co/labs/helm/)

***

# exercises

> You have access to multiple clusters from your main terminal throught `kubeclt` context. Write all those context names into `contexts`. 

`k config get-contexts  > contexts`

`echo `kubectl config get-contexts`  > context_default_kubectl.sh`

> Next write a command to display the `current context` into `context_default_kubectl.sh`, the command should use `kubectl`. 

`echo 'kubectl config current-context' > context_default_kubectl.sh`

`bash context_default_kubectl.sh`

`sh context_default_kubectl.sh`

> Finally write a second command doing the same thing into `context_default_no_kubectl.sh`, but without the use of `kubectl`.

`echo 'bash context_default_kubectl.sh' > context_default_no_kubectl.sh`

> Use context: `kubectl config use-context default`. Create a single pod of image `httpd:2.4.41-alpine` in namespace `default`. The pod should be named `pod1` and the container should be named `pod1-container`. This pod should only be schedule on a master node, do not add new labels any nodes. Shorty write the reason on why pods are by default not scheduled on master nodes into 'mester_schedule_reason'

`k config use-context default`

`k config current-context`

`k run -n default pod1 --image=httpd:2.4.41-alpine --dry-run=client -oyaml > 2.yaml`

`k get nodes`

`# spec.nodeName: ...`

`k describe pod/pod1`

`write reason to file about Taints`

> Use context 'kubectl config use-context default'. There are two Pods named `abs-*` in `default` namespace. C13 management asked you to scale the Pods down to one replica to save resources. Record the action.

`k get all -n default`

`k edit statefulset` -n default`

> Use context: `kubectl config use-context default`. There are various Pods in all namespaces. Write a command into `find_pods.sh` which list all Pods sorted by their AGE (`metadata.creationTimestamp`). Write a second command into `find_pods_uid.sh` which lists all Pods sorted by field `metadata.uid`. Use `kubectl` sorting for both commands.

[find_pods_uid.txt](https://github.com/oleksiy5/ckad/files/10441810/find_pods_uid.txt)
[find_pods.txt](https://github.com/oleksiy5/ckad/files/10441811/find_pods.txt)

> Use context `kubectl config use-context default`. 
> Create a new `PersistentVolume` named `safari-pv`. It should have a capacity of `2Gi` accessMode `ReadWriteOnce`, hostPath `/Volumes/Data` and `stogaeClassName defined`. 
> Next create a new PersistentVolumeClaim in namespace `project-tiger` named `safari-pvc`. It should request `2Gi` storage, accessMode `ReadWriteOnce` and should `define a storageClassName`. The PVC should bound to the PV correctly. 
> Finally create a new Deployment `safari` in namespace `project-tiger` with mounts that volume at `/tmp/safari-data`. The Pods of that Deployment should be of image `httpd:2.4.41-alpine`.

`kubectl config use-context default`

`k create ns project-tiger`

[pvc.txt](https://github.com/oleksiy5/ckad/files/10442056/pvc.txt)
[pv.txt](https://github.com/oleksiy5/ckad/files/10442057/pv.txt)

`k create deployment safari --image=httpd:2.4.41-alpine --dry-run=client -oyaml > d.txt`

[d.txt](https://github.com/oleksiy5/ckad/files/10442092/d.txt)

> Use context: `kubectl config use-context default`.
> The metric-server hasn't been installed yet in the clusetr, but it's something that should be done soon. Your college would already like to know the `kubectl` command to: /1/ show node resource usage. /2/ show pod and their containers usage. Pleas write the commands into `node.sh` and `pod.sh` .

[pod.txt](https://github.com/oleksiy5/ckad/files/10442115/pod.txt)
[node.txt](https://github.com/oleksiy5/ckad/files/10442116/node.txt)

> Use context: `kubectl config use-context default`. Create a new `ServiceAccount` `processor` in namespace `project-hamster`. Create a `Role` and `RoleBinding`, both names `processor` as well. These should allow the a new SA to only create `Secrets` and `ConfigMaps` in that namespace.

`k create ns project-hamster`

[sa.txt](https://github.com/oleksiy5/ckad/files/10442164/sa.txt)

[r.txt](https://github.com/oleksiy5/ckad/files/10442235/r.txt)

[rb.txt](https://github.com/oleksiy5/ckad/files/10444759/rb.txt)


> Use context: `kubectl config use-context default`. Use namespace `project-tiger` for the following. Create a `DaemonSet` named `ds-important` with image `httpd:2.4-alpine` and labels `id=ds-important` and `uid=281`. The pods it creates should request `10` milicore CPU and `10` mebibite memory. The pods of that DaemonSet should run on all nodes, master and worker.

`k create ns project-tiger`

`k explain daemonset.spec --recursive | grep -C 5 -i node`

`k explain daemonset.spec.template.spec | grep -i nodeName`

[ds.txt](https://github.com/oleksiy5/ckad/files/10444980/ds.txt)

`k get daemonset -n project-tiger --show-labels`

> Create a pod names `multi-container-playgroud` in ns `default` with three containers, named `c1`, `c2`, `c3`. There should be a volume attached to that pod and mounted into every container, but the volume shouldn't be persisted or shared with other pods.
> Container `c1` should be of image `nginx:1.17.6-alpine` and have the name of the node where its Pod is running on value available as environment variable `MY_NODE_NAME`.
> Container `c2` should be of image `busybox:1.31.1` and write the output of the `date` command every second in the shared volume into file `date.log`. You can use `while true; do date > /your/vol/path/date.log; sleep 1; done`
> Container `c3` should be of image `busybox:1.31.1` and constantly send the content of the file `date.log` from the shared volume to `stdout`. You can use `tail -f /your/vol/path/date.log` for this.
> Check the logs of container `c3` to confirm the correct setup.

`k exec -it multi-container-playgroud -c c1 -- env | grep -i my_node`

`k exec -it multi-container-playgroud -c c2 -- cat /your/vol/path/date.log`

`k logs multi-container-playgroud -c c3`

[pod.txt](https://github.com/oleksiy5/ckad/files/10452919/pod.txt)




