# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)


***

# [Sidecars]

[p.txt](https://github.com/oleksiy5/ckad/files/10416512/p.txt)

`k get po -o wide`

`curl <pod ip>`

***

#    [Network policy]

_setup_

`k create ns web`

`k run db --image=redis`

`k run app --image=nginx`

`k label po/db role=db`

`k label po/app role=app`

`k get po --show-labels`

`k run worker --image=busybox -- sleep 1h`

_add netpol_ : `Block all incoming/outgoing connections`

  



>> to do whole exrercises...
https://kubernetes-tutorial.schoolofdevops.com/network_policies/



#    [Commands & arguments]

(https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)

AFRET READ THIS:
https://www.whizlabs.com/blog/ckad-exam-preparation/ 
