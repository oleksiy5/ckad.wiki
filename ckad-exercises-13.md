# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)


***

# Scheduling

> Shedule a nginx pod on specific node using NodeName.

`k explain pod.spec.nodeName`

`k run ng --image=nginx --dry-run=client -oyaml > p.txt`

> Schedule a nginx pod based on node label using nodeSelector.

`k label node ubuntu app=web`

`k get node ubuntu --show-labels`

`k explain pod.spec --recursive  | grep -i nodeSel`

`k run ng --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10398999/p.txt)

> Taint a node with key=spray, value=mortein and effect=NoSchedule. Check that new pods are not scheduled on it.

`k taint node ubuntu spray=mortein:NoSchedule`

`k run ng --image=nginx`

`k get po`

> Create another pod called ng with nginx image, which tolerates the above taint.

`k explain pod.spec.tolerations --recursive | grep -C 15 -i tolerations`

[p.txt](https://github.com/oleksiy5/ckad/files/10399040/p.txt)

> Add label color=blue to one node and create nginx deployment called blue with 5 replicas and node Affinity rule to place the pods onto the labeled node.

`k label nodes ubuntu color=blue`

`k explain pod.spec --recursive | grep -C 10 -i nodeA`

[p.txt](https://github.com/oleksiy5/ckad/files/10399074/p.txt)

***

# Configurations

> Create a configmap named my-config with values key1=val1 and key2=val2. Check it's values.

`k create configmap my-config --from-literal=key1=val1 --from-literal=key2=val2`

`k describe cm my-config`

> Create a configMap called opt with value key5=val5. Create a new nginx-opt pod that loads the value from key key5 in an env variable called OPTIONS.

`k create cm opt --from-literal=key5=val5`

`k run nginx-opt --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10399945/p.txt)

'k exec nginx-opt -it -- env | grep -i OPTIONS'

> Create a configmap anotherone with values var6=val6 and var7=val7. Load this configmap as an env variables into a nginx-sec pod.

`k create configmap anotherone --from-literal=var6=val6 --from-literal=var7=val7`

`k run nginx-sec --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10400004/p.txt)

`k exec nginx-sec -it -- env | grep -i var`

> Create a configMap cmvolume with values var8=val8 and var9=val9. Load this as a volume inside an nginx-cm pod on path /etc/spartaa. Create the pod and 'ls' into the /etc/spartaa directory.

`k create cm cmvolume --from-literal=var8=val8 --from-literal=var9=val9`

`k run nginx-cm --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10400045/p.txt)

`k exec -it nginx-cm -- ls /etc/spartaa`

> Create an nginx-requests pod with requests cpu=100m, memory=256Mi and limits cpu=200m, memory=512Mi.

[p.txt](https://github.com/oleksiy5/ckad/files/10400294/p.txt)

> Create a secret called mysecret with values password=mypass and check its yaml.

`k create secret generic mysecret --from-literal=password=mypass`

`k get secrets mysecret -o yaml`

> Create an nginx pod that mounts the secret mysecret in a volume on path /etc/foo.

`k run ng --image=nginx --dry-run=client -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10400373/p.txt)

`k exec -it ng -- cat /etc/foo/password`

***

# Observability

> Get the list of nodes in JSON format and store it in a file.
    
`k get nodes -o json > node.txt`

> Get CPU/memory utilization for nodes.

`k top node`

> Create an nginx pod with a liveness probe that just runs the command ls. Check probe status.

[p.txt](https://github.com/oleksiy5/ckad/files/10400521/p.txt)

`k describe po/ng | grep -i live`

> Create an nginx pod (that includes port 80) with an HTTP readinessProbe on path '/' on port 80.

[p.txt](https://github.com/oleksiy5/ckad/files/10400556/p.txt)

> JSON PATH query to retrieve the osImages of all the nodes.

`k get nodes -o jsonpath="{.items[*].status.nodeInfo.osImage}"`

***

# Storage

> Create a PersistentVolume of 1Gi, called 'myvolume-practice'. Make it have accessMode of 'ReadWriteOnce' and 'ReadWriteMany', storageClassName 'normal', mounted on hostPath '/etc/foo'. List all PersistentVolume

[pv.txt](https://github.com/oleksiy5/ckad/files/10400667/pv.txt)

> Create a PersistentVolumeClaim called 'mypvc-practice' requesting 400Mi with accessMode of 'ReadWriteOnce' and storageClassName of normal. Check the status of the PersistenVolume.

[pvc.txt](https://github.com/oleksiy5/ckad/files/10400688/pvc.txt)

> Create a busybox pod with command 'sleep 3600'. Mount the PersistentVolumeClaim mypvc-practice to '/etc/foo'. Connect to the 'busybox' pod, and copy the '/etc/passwd' file to '/etc/foo/passwd'.
  
[p.txt](https://github.com/oleksiy5/ckad/files/10400733/p.txt)

`k exec -it busybox -- cp /etc/passwd /etc/foo/passwd`

> Create a second pod which is identical with the one you just created (use different name). Connect to it and verify that '/etc/foo' contains the 'passwd' file. Delete the pods.

[p.txt](https://github.com/oleksiy5/ckad/files/10400755/p.txt)

`k exec -it busybox2 -- cat /etc/foo/passwd`

***

# Security

> Create busybox-user pod that runs sleep for 1 hour and has user ID set to 101. Check the UID from within the container.

[p.txt](https://github.com/oleksiy5/ckad/files/10400990/p.txt)

`k exec -it pods/busybox-user -- id`

> Create the YAML for an nginx pod that has capabilities "NET_ADMIN" and "SYS_TIME".

[p.txt](https://github.com/oleksiy5/ckad/files/10401016/p.txt)

***

# rbac

[rbac](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

[cmd](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-rolebinding-em-)

`Role`, `ClusterRole`, `RoleBinding`, `ClusterRoleBinding`

> Create a new service account with the name pvviewer-practice. Grant this Service account access to list all PersistentVolumes in the cluster by creating an appropriate cluster role called pvviewer-role-practice and ClusterRoleBinding called pvviewer-role-binding-practice

`k create serviceaccount pvviewer-practice`

`k create clusterrole pvviewer-role-practice --verb=list --resource=pv`

`create clusterrolebinding pvviewer-role-binding-practice --clusterrole=pvviewer-role-practice --serviceaccount=default:pvviewer-practice`

***

# Networking

> Create a pod with image nginx called nginx-1 and expose its port 80.

`k run nginx-1 --image=nginx --port=80 --expose`

> Get service's ClusterIP, create a temp busybox-1 pod and 'hit' that IP with wget.

`k get svc nginx-1 -o wide`

`k run busybox-1 --image=busybox -it --rm -- wget -qO- 10.43.177.145`

> Convert the ClusterIP to NodePort for the same service and find the NodePort. Hit the service(create temp busybox pod) using Node's IP and Port.

`k edit svc nginx-1`

`k run busybox-1 --image=busybox -it --rm -- wget -qO- ubuntu:32082`

`k describe nodes ubuntu | grep -i ip`

`k run busybox-1 --image=busybox -it --rm -- sh`

`wgte -qO- <ip>:<port>`

> Create an nginx-last deployment of 2 replicas, expose it via a ClusterIP service on port 80. Create a NetworkPolicy so that only pods with labels 'access: granted' can access the deployment.

`k create deployment nginx-last --image=nginx --replicas=2 --port=80`

`k expose deployment/nginx-last`

[np.txt](https://github.com/oleksiy5/ckad/files/10409107/np.txt)

`k run tmp3 --image=busybox --labels=access=granted  -it --rm -- sh`

`wget -O- <svc ip>`

***

# Challenging

> Create an nginx pod called nginx-resolver using image nginx, expose it internally with a service called nginx-resolver-service. Test that you are able to look up the service and pod names from within the cluster. Use the image: busybox:1.28 for dns lookup.

`k run nginx-resolver --image=nginx --port=80`

`k expose pod/nginx-resolver`

`k get all`

`k run -it --rm --image=busybox:1.28 -- sh`

`wget http://nginx-resolver`

> List the InternalIP of all nodes of the cluster.

`k describe nodes --all-namespaces | grep -i internal-ip`

`k get nodes --all-namespaces -oyaml | grep -i internal-ip`

> Taint one worker node to be Unschedulable. Once done, create a pod called dev-redis with image redis:alpine to ensure workloads are not scheduled to the tainted node. Finally, create a new pod called prod-redis with image redis:alpine with toleration to be scheduled on the tainted node.

`kubectl taint nodes ubuntu key1=value1:NoSchedule`

`k describe nodes ubuntu | grep -i taints`

`k run dev-redis --image=redis:alpine`

`k get po/dev-redis -oyaml > p.txt`

[p.txt](https://github.com/oleksiy5/ckad/files/10416463/p.txt)

> Create a Pod called redis-storage with image redis:alpine with a Volume of type emptyDir that lasts for the life of the Pod. Use volumeMount with mountPath = /data/redis.

[p.txt](https://github.com/oleksiy5/ckad/files/10416472/p.txt)

`k exec -it redis-storage -- ls /data/`

> Create a new deployment called nginx-deploy, with image nginx:1.16 and 1 replica. Record the version. Next upgrade the deployment to version 1.17 using rolling update. Make sure that the version upgrade is recorded in the resource annotation.

`k create deployment nginx-deploy --image=nginx:1.16 --replicas=1`

`k set image deploy/nginx-deploy nginx=nginx:1.17`

`k annotate deployments.apps nginx-deploy v=1.17`

`k get deployments.apps nginx-deploy -oyaml | grep -C 2 -i anno`

DO THAT
https://github.com/StenlyTU/K8s-training-official

***

# [Sidecars]
(https://medium.com/bb-tutorials-and-thoughts/kubernetes-learn-sidecar-container-pattern-6d8c21f873d) 

#    [Network policy]

(https://reuvenharrison.medium.com/an-introduction-to-kubernetes-network-policies-for-security-people-ba92dd4c809d)

#    [Commands & arguments]

(https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)

AFRET READ THIS:
https://www.whizlabs.com/blog/ckad-exam-preparation/ 
