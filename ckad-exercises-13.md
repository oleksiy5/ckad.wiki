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

DO THAT
https://github.com/StenlyTU/K8s-training-official


AFRET READ THIS:
https://www.whizlabs.com/blog/ckad-exam-preparation/ 
