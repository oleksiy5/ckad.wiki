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

Create a namespace called `brain` in your cluster. Run the following pods in this namespace:

/1/ A pod called `neuron` with a single container running the `kubegoldenguide/simple-http-server` image.

/2/ A pod called `synapsa` that has one container running the `kubegoldenguide/alpine-spin:1.0.0` image, and one container running `nginx:1.7.9`.

Write down the output of `kubectl get pods` for the `brain` namespace.


## a1

`k create ns brain`

`k -n brain run neuron --image=kubegoldenguide/simple-http-server --restart=Never`

`k -n brain run synapsa --image=kubegoldenguide/alpine-spin:1.0.0 --restart=Never --dry-run=client -oyaml> synapsa.txt`

[synapsa.txt](https://github.com/oleksiy5/ckad/files/10341551/synapsa.txt)

`k create -f synapsa.txt`

`k -n brain get pods`

# q2

All operations in this question should be performed in the `cancer` namespace.
Create a ConfigMap called `meta-config` that contains the following two entries:

* `conn_str` set to `localhost:4096`
* `ex_url` set to `google.com`

Run a pod called `brain-cancer` with a single container running the `kubegoldenguide/alpine-spin:1.0.0` image, and expose these configuration settings as environment variables inside the container.


## a2

`k create ns cancer`

`k -n brain create configmap meta-config --from-literal=conn_str=localhost:4096 --from-literal=ex_url=google.com`

`k -n brain run brain-cancer --image=kubegoldenguide/alpine-spin:1.0.0 --dry-run=client -oyaml > brain-cancer.txt`

[brain-cancer.txt](https://github.com/oleksiy5/ckad/files/10341629/brain-cancer.txt)

`k create -f brain-cancer.txt`

`k -n brain exec -it brain-cancer -- printenv | grep -C 2 -i conn_str`

# q3

_setup env_

[cmd.txt](https://github.com/oleksiy5/ckad/files/10341874/cmd.txt)

`sh cmd.txt`

All operations in this question should be performed in the `sputnik` namespace. Create a pod named `mir` that has `two` containers. Both containers should run the `kubegoldenguide/alpine-spin:1.0.0` image. The first container should run as user ID `1000`, and the second container with user ID `2000`. Both containers should use file system group ID `3000`.

## a3

`k -n sputnik run mir --image=kubegoldenguide/alpine-spin:1.0.0 --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10341927/pod.txt)

`k -n sputnik exec -it mir -c mir1 -- id` 

> uid=1000 gid=0(root) groups=3000

`k -n sputnik exec -it mir -c mir2 -- id`

> uid=2000 gid=0(root) groups=3000


# q4

_setup env_

[cmd.txt](https://github.com/oleksiy5/ckad/files/10341962/cmd.txt)

`sh cmd.txt`

All operations in this question should be performed in the `military` namespace. This question will require you to create a pod named `tank` that runs the image `kubegoldenguide/question-thirteen`. This image is in the main Docker repository at hub.docker.com.

This image is a web server that has a health endpoint served at `/health`. The web server listens on port `8000`. (_It runs Python’s SimpleHTTPServer._) It returns a 200 status code response when the application is healthy. The application typically takes `60 seconds` to start.

Create a pod called `tank` to run this application, making sure to define `liveness and readiness` probes that use this health endpoint.


## a4

`k -n military run tank --image=kubegoldenguide/question-thirteen --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10342037/pod.txt)

`k -n military get po -o wide`

`k -n military exec -it tank -- sh`

`ps`

`wget -qO- 10.42.0.14:8000/health`

# q5

_setup env_

[cmd.txt](https://github.com/oleksiy5/ckad/files/10342217/cmd.txt)

`sh cmd.txt`

All operations in this question should be performed in the `music` namespace. Create a file called `dep.txt` that declares a deployment in the `music` namespace, with `6` replicas running the `nginx:1.7.9` image.
Each pod should have the label `app=revproxy`. The deployment should have the label `client=user`. 
Configure the deployment so that `when the deployment is updated`, the `existing pods are killed off before new pods are created to replace them`.


## a5

`k -n music create deployment dep --image=nginx:1.7.9 --replicas=6 --dry-run=client -oyaml > dep.txt`

[dep.txt](https://github.com/oleksiy5/ckad/files/10342292/dep.txt)



https://dzone.com/articles/answers-to-5-kubernetes-ckad-practice-questions?ref=morioh.com&utm_source=morioh.com