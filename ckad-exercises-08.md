# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)

# tip

`k describe pod/name | grep -C 5 -i request`


# q1

It is always useful to look at the resources your applications are consuming in a cluster. 

_Task_

From the pods running in namespace `stress` , write the name only of the pod that is consuming the most CPU to file /opt/KDOBG030l/pod.txt, which has
already been created.

## a1

`k top pods -n stress`

`echo <pod name> > stress`


# q2

_setup env_

[cmd.txt](https://github.com/oleksiy5/ckad/files/10356957/cmd.txt)

`sh cmd.txt`

Create a new deployment for running `nginx` with the following parameters:

> /1/ Run the deployment in the `farm` namespace. The namespace has already been created.

> /2/ Name the deployment `frontend` and configure with `4` replicas.

> /3/ Configure the pod with a container image of `lfccncf/nginx:1.13.7`

> /4/ Set an environment variable of NGINX_PORT=8080 and also expose that port for the container above.

## a2

`k -n farm create deploy frontend --image=lfccncf/nginx:1.13.7 --replicas=4 --port=8080 --dry-run=client -oyaml > dep.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10357002/dep.txt)

# q3

_setup env_

`k create ns web`

A web application requires a specific version of redis to be used as a cache. 

_Task_

Create a `pod` with the following characteristics, and leave it running when complete:

/1/ The pod must run in the `web` namespace. The namespace has already been created.

/2/ The name of the pod should be `cache`.

/3/ Use the lfccncf/redis image with the `3.2` tag

/4/ Expose port `6379`

## a3

`k -n web run cache --image=lfccncf/redis:3.2 --port=6379`

# q4

_setup env_

`k create ns glob`

`k -n glob create deployment country --image=nginx`

You have been tasked with scaling an existing deployment for availability, and creating a service to expose the deployment within your infrastructure. 

_Task_

Start with the deployment named `country` which has already been deployed to the namespace `glob`. Edit it to:

/1/ Add the `func=web` key/value label to the pod template metadata to identify the pod for the service definition

/2/ Have `4` replicas

Next, create and deploy in namespace `glob` a service that accomplishes the following:

/1/ Exposes the service on TCP port `8080`

/2/ is mapped to me pods defined by the specification of `country`

/3/ Is of type `NodePort`

/4/ Has a name of `russia`

## a4

`k -n glob label deploy/country func=web`

`k -n glob get deploy --show-labels`

`k -n glob scale deploy/country --replicas=4`

`k -n glob expose deployment country --name=russia --port=8080 --type=NodePort`

`k -n glob get svc`

# q5

_setup_

A project that you are working on has a requirementfor persistent data to be available. 

_Task_

To facilitate this, perform the following tasks:

/1/ Create a file on node `ubuntu` (_or your_) at `/opt/index.html` with the content `acc=fin`

/2/ Create a PersistentVolume named `task-pv-volume` using `hostPath` and allocate `1Gi` to it, specifying that the volume is at `/opt/data` on the cluster's node. The configuration should specify the access mode of `ReadWriteOnce`. It should define the StorageClass name `exam` for the PersistentVolume , which will be used to bind PersistentVolumeClaim requests to this PersistenetVolume.

/3/ Create a PefsissentVolumeClaim named `task-pv-claim` that requests a volume of at least `100Mi` and specifies an access mode of `ReadWriteOnce`

/4/ Create a pod that uses the PersistentVolmeClaim as a volume with a label `app: my-storage-app` mounting the resulting volume to a mountPath
`/usr/share/nginx/html` inside the pod.

## a5

`k get nodes`

`ssh <node ip>`

`cd opt`
`mkdir data`
`cat index.html`
`acc=fin`

[pv.txt](https://github.com/oleksiy5/ckad/files/10357331/pv.txt)

[pvc.txt](https://github.com/oleksiy5/ckad/files/10357332/pvc.txt)

[pod.txt](https://github.com/oleksiy5/ckad/files/10357347/pod.txt)

https://docs.kubermatic.com/kubermatic/v2.21/tutorials-howtos/manage-workers-node/ssh-access-to-worker-node/
<< to do how to log on node and add file

.........................
https://www.dumpsolutions.com/CKAD-dumps/