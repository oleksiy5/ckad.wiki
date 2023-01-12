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

DO THAT
https://github.com/StenlyTU/K8s-training-official


AFRET READ THIS:
https://www.whizlabs.com/blog/ckad-exam-preparation/ 
