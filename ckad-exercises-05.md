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

[env.txt](https://github.com/oleksiy5/ckad/files/10329927/env.txt)

_and network policy:_ `k create -f np.txt`  

[np.txt](https://github.com/oleksiy5/ckad/files/10329933/np.txt)

Update the pods `orca` and `orca2` in the `offshore` namespace to use a NetworkPolicy allowing the Pods `to send` and `receive` traffic between each other (`orca-access=true`).

## a2

`k -n offshore label pod/orca orca-access=true`

`k -n offshore label pod/orca2 orca-access=true`

_test_

`k -n offshore exec -it orca -- sh`

`k -n offshore exec -it orca2 -- sh`

_help_

[network-policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

# q3

_setup env:_

`sh cmd.txt`

[cmd.txt](https://github.com/oleksiy5/ckad/files/10334228/cmd.txt)

`k create -f env.txt`

[env.txt](https://github.com/oleksiy5/ckad/files/10334229/env.txt)



You are asked to prepare a `canary deployment` for testing a new application release.

Task:
Create an identical deployment named `tuna` based on `blue-whale` deployment, in the same namespace.

- A maximum number of `10` pods run in the `shark` namespace.

- `40%` of the `goldfish` traffic goes to the `tuna` pod(s)


## a3

`k -n shark get deploy/blue-whale -oyaml > tuna.txt`

[tuna.txt](https://github.com/oleksiy5/ckad/files/10334257/tuna.txt)

`k create -f tuna.txt`

`k -n shark get deploy`

`k -n shark scale deploy/tuna --replicas 4`

`k -n shark get deploy`

`k -n shark get pod`


# q4

_setup env:_

[cmd.txt](https://github.com/oleksiy5/ckad/files/10334337/cmd.txt)

`sh cmd.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10341301/dep.txt)

`k create -f dep.txt`

[rq.txt](https://github.com/oleksiy5/ckad/files/10341303/rq.txt)

`k create -f rq.txt`

[cmd2.txt](https://github.com/oleksiy5/ckad/files/10341310/cmd2.txt)

`sh cmd2.txt`

_Task:_

Create Deployment named `mol` in the `chem`, asign  resources.

Update the nosol Deployment so that the Pod:

1) Request 160M of memory for its Container

2) Limits the memory to half the maximum memory constraint set for the crayfah name space.

## a4

`k -n chem get resourcequotas`

> NAME   AGE   REQUEST                                          LIMIT
> rc     81s   requests.cpu: 0/200m, requests.memory: 0/200Mi   limits.cpu: 0/500m, limits.memory: 0/400Mi

`k -n chem edit deployments.apps mol2`

_old_
>         resources:                         
>           limits:                          
>             cpu: 500m                      
>             memory: 1Gi                    
>           requests:                  
>             cpu: 500m         
>             memory: 1Gi   
_new_
>         resources:                         
>           limits:                          
>             cpu: 500m                      
>             memory: 400Mi                  
>           requests:                  
>             cpu: 200m         
>             memory: 200Mi  
...
_OR_

`k -n chem set resources deploy/mol2 -c=nginx --limits=cpu=500m,memory=400Mi --requests=cpu=200m,memory=200Mi`


https://www.pass4success.com/linux-foundation/exam/ckad <<TODO
