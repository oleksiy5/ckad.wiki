# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)


***

# [Sidecars]

[p.txt](https://github.com/oleksiy5/ckad/files/10416512/p.txt)

`k get po -o wide`

`curl <pod ip>`

***

# [Network policy]

_setup_

`k create ns web`

`k label ns web proj=web`

`k run db --image=redis --namespace web`

`k run app --image=nginx --namespace web`

`k -n web label po/db role=db`

`k -n web label po/app role=app`

`k  -n web get po --show-labels`

`k -n web run worker --image=busybox -- sleep 1h`

_add netpol_ : `Block all incoming/outgoing connections`

[np.txt](https://github.com/oleksiy5/ckad/files/10416744/np.txt)

_test from other ns_ : `k run tmp -it --rm --image=busybox -- sh` _#deny_

_add netpol_ : `Enabling external traffic to outward facing applications`

[np2.txt](https://github.com/oleksiy5/ckad/files/10419312/np2.txt)

_test from other ns_ : `k run tmp -it --rm --image=busybox -- sh` _#allow_

_add netpol_ : `Enabling communication between pods in the same namespace`

[np3.txt](https://github.com/oleksiy5/ckad/files/10419314/np3.txt)

_test from web ns_ : `k exec -it worker -n web -- sh`

`while true; do date; sleep 1;wget -qO- 10.42.0.10 | grep h1 ; done`

>> to do whole exrercises...
https://kubernetes-tutorial.schoolofdevops.com/network_policies/



#    [Commands & arguments]

(https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)

AFRET READ THIS:
https://www.whizlabs.com/blog/ckad-exam-preparation/ 
