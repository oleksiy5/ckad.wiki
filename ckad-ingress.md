# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

# all ok 1 

# intro

In Kubernetes (K8s), an Ingress is a resource that allows you to configure an HTTP or HTTPS route to one or more Services within a cluster. It acts as a reverse proxy, routing incoming traffic to the appropriate Service based on the hostname and path specified in the request. This allows you to expose multiple Services on a single IP address or domain name, and also provides features such as SSL termination, authentication, and rate limiting. Ingress resources are typically implemented using an Ingress controller, which is a program that runs within the cluster and configures a reverse proxy to handle the Ingress traffic. Some popular Ingress controllers include NGINX, HAProxy, and Istio.

> kubectl create ingress NAME --rule=host/path=service:port[,tls[=secret]]

> kubectl create ingress simple --rule="foo.com/bar=svc1:8080,tls=my-cert"

[ingress-nginx/deploy](https://kubernetes.github.io/ingress-nginx/deploy/)

[kubernetes-ingress-for-beginners](https://thenewstack.io/kubernetes-ingress-for-beginners/)

![obraz](https://user-images.githubusercontent.com/17309300/211177154-62af50ae-7a77-4d3e-a867-fa1ca88bf7a0.png)

[ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

# ingress

_setup_

`k create configmap cm-ng --from-literal=key1=foo --from-literal=key2=boo`

[ng2.txt](https://github.com/oleksiy5/ckad/files/10367727/ng2.txt)
[ng1.txt](https://github.com/oleksiy5/ckad/files/10367728/ng1.txt)

`k expose deploy ng1`

`k expose deploy ng2`

`k get svc`

`curl <ip svc 1>:<port>` 

`curl <ip svc 2>:<port>`

_create ingress_

`kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.5.1/deploy/static/provider/cloud/deploy.yaml
`

`kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s`

[ingress.txt](https://github.com/oleksiy5/ckad/files/10367816/ingress.txt)

`k create -f ingress.txt`

`kubectl port-forward --namespace=ingress-nginx service/ingress-nginx-controller 8080:80`

_test_

`http://ng1.localdev.me:8080/`

> foo

`http://ng2.localdev.me:8080/`

> boo




***

How would you configure a Kubernetes ingress to route traffic to multiple services based on the hostname or path?

example:

`kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.3.0/deploy/static/provider/cloud/deploy.yaml`

`kubectl get pods --namespace ingress-nginx`

`kubectl get service ingress-nginx-controller --namespace=ingress-nginx`

[p1.txt](https://github.com/oleksiy5/ckad/files/10473655/p1.txt)

[p2.txt](https://github.com/oleksiy5/ckad/files/10473616/p2.txt)

[in.txt](https://github.com/oleksiy5/ckad/files/10474000/in.txt)

***
Do this exercise and remember about ingress `k get ingressclass`:

[ingress-create](https://killercoda.com/killer-shell-ckad/scenario/ingress-create)

