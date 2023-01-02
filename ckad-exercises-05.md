# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

# tip

`k config current-context`

`k config set current-context <name>`

`k config use-context <name>`

`k describe pod/name | grep -C 5 -i request`

# q1

Create a Pod named `nginx` resources in the existing pod resources namespace. Specify a single container using `nginx:stable` image. Specify a resource request of `300m` cpus and `1Gi` of memory for the Pod's container.

## a1

`k run nginx --image=nginx:stable --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10329783/pod.txt)

_help_

[manage-resources-containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

# q2

_Install Calico for policy:_

`curl https://docs.projectcalico.org/manifests/canal.yaml -O`

`kubectl apply -f canal.yaml`

_Upload environment:_ `sh env.txt` 

[env.txt](https://github.com/oleksiy5/ckad/files/10329813/env.txt)

_and network policy:_ `k create -f np.txt`  

[np.txt](https://github.com/oleksiy5/ckad/files/10329824/np.txt)

`k -n offshore exec tmp -it --rm --image=alpine -- sh`

Update the pod `orca` in the `offshore` namespace to use a NetworkPolicy allowing the Pod `to send` and `receive` traffic only to and from the pods `web` and `db`.

## a2

todo to understane tewrok polic https://zoltanaltfatter.com/2021/01/10/kubernetes-network-policies/

_help_

[network-policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
