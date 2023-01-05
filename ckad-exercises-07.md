# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

# tip

`k describe pod/name | grep -C 5 -i request`


# q1
A web application requires a specific version of `redis` to be used as a cache.

_Task_

Create a pod with the following characteristics, and leave it running when complete:
> The pod must run in the `web` namespace.

The namespace has already been created
> The name of the pod should be `cache`
> Use the `lfccncf/redis` image with the `3.2 tag`
> Expose port `6379`

## a1

`k create ns web`

`k run cache2 --image=lfccncf/redis:3.2 --port=6379 -n web`

`k -n web get po`


# q2

_setup env_

`sh cmd.txt`

[cmd.txt](https://github.com/oleksiy5/ckad/files/10349199/cmd.txt)

[pod.txt](https://github.com/oleksiy5/ckad/files/10349198/pod.txt)

`k create -f pod.txt`

Your task is is find crashed pod. Then write `pod name`, `namespace` and `crashed reason` to file `log.txt`.

## a2

`k get po --all-namespaces -o wide`

`k get po --all-namespaces --field-selector status.phase!=Running,metadata.namespace!=kube-system`

`k get po --all-namespaces --field-selector status.phase!=Running,metadata.namespace!=kube-system | awk {'print $1" " $2" " $4'} | column -t > log.txt`

[log.txt](https://github.com/oleksiy5/ckad/files/10349304/log.txt)

# q3

_setup env_

ns

network policy



_Task_

You have rolled out a new pod to your infrastructure and now you need to allow it to communicate with the `web` and `storage` pods but nothing else. Given the running pod kdsn00201 -newpod edit it to use a network policy that will `allow it to send and receive traffic only to and from the web and storage pods`.



## a3


..
https://myitguides.com/CKAD-exam-questions