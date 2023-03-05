# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)

# tip

`k describe pod/name | grep -C 5 -i request`


# q1 _OK 1, 2_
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


# q2 _OK 1, 2_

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

# q3 _OK 1, 2_

_setup env_

`kubectl create ns tensor`

[Install Calico](https://projectcalico.docs.tigera.io/getting-started/kubernetes/self-managed-onprem/onpremises)

_Task_

Create namespace `tensor`. The whole task should be done at this namespace.

Create two pods:
/1/ Named `web1`, image `nginx`, add label `istensor=true`
/2/ Named `web2`, image `nginx`, add label `istensor=true`

Create a network policy for that pods that will allow to send and receive traffic `only to and from` the `web1` and `web2` pods.



## a3

`k create ns tensor`

`k -n tensor run web1 --image=nginx`

`k -n tensor run web2 --image=nginx`

`k -n tensor label pods/web1 istensor=true`

`k -n tensor label pods/web2 istensor=true`

`k -n tensor get pod`

`k -n tensor get po -o wide`

_test_

`k -n tensor exec -it web1 -- curl <ip web2>`

`k -n tensor exec -it web2 -- curl <ip web1>`

`k -n tensor run tmp2 --rm -it --image=nginx -- curl <ip web1 or web2>`

_now add network policy based on istensor=true_

`k get po -n tensor --show-labels`

_test_

`k -n tensor get po -o wide | awk {'print $1 " "$6'} | column -t`

[np.txt](https://github.com/oleksiy5/ckad/files/10350674/np.txt)

`k create -f np.txt`

`k -n tensor exec -it web1 -- curl <ip web2>` _<< should connect_

`k -n tensor exec -it web2 -- curl <ip web1>` _<< should connect_

`k -n tensor run test --rm -it --image=nginx -- sh` _<< should not (!) connect_

`curl <IP pod>`

_help_

[network-policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

# q4 _OK 1, 2_

_setup env_

[cmd.txt](https://github.com/oleksiy5/ckad/files/10356671/cmd.txt)

`sh cmd.txt`

A deployment is falling on the cluster due to an incorrect image being specified. Locate the deployment, and fix the problem.

## a4

`k get deploy --all-namespaces`

`k get po --all-namespaces --field-selector status.phase!=Running,metadata.namespace!=kube-system`

`k -n animal get deploy`

`k -n animal describe deploy/hen | grep -C 1 -i image`

`k -n animal describe deploy/hen | grep -C 1 -i image`

`k -n animal describe deploy/hen | grep -C 5 -i container`

`k -n animal set image deploy/hen nginy=nginx`

# q5 _ok 1,2 _

Developers occasionally need to submit pods that run periodically.

Follow the steps below to create a pod that will start at a predetermined time and which runs to completion only once each time it is started:

/1/ Create a YAML formatted Kubernetes manifest `cj.yaml` that runs the following shell command: `date` in a single `busybox` container. The command should run every `minute` and must complete within `22` seconds or be terminated by Kubernetes. The Cronjob named and container name should both be `hello`.

/2/ Create the resource in the above manifest and verify that the job executes successfully at least once 

## a5

[cmd.txt](https://github.com/oleksiy5/ckad/files/10356815/cmd.txt)

`k explain cronjob.spec.jobTemplate.spec.activeDeadlineSeconds`

`k get cj -o wide`

_help_

[cron-jobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

https://myitguides.com/CKAD-exam-questions