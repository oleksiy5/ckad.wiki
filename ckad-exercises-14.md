# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)


***

# [Sidecars]

[p.txt](https://github.com/oleksiy5/ckad/files/10416512/p.txt)

`k get po -o wide`

`curl <pod ip>`

***

#    [Network policy]

`wget https://raw.githubusercontent.com/wuestkamp/k8s-challenges/master/6/scenario.yaml`

`k create -f scenario.yaml`

`watch "kubectl config current-context; echo ''; kubectl config view | grep namespace; echo ''; kubectl get namespace,pod,svc,deployment,networkpolicy -o wide"`



https://faun.pub/kubernetes-ckad-weekly-challenge-6-networkpolicy-6cc1d390f289



#    [Commands & arguments]

(https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)

AFRET READ THIS:
https://www.whizlabs.com/blog/ckad-exam-preparation/ 
