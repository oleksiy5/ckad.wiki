# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)

# ingress

_setup_

`k create configmap cm-ng --from-literal=key1=foo --from-literal=key2=boo`

[ng1.txt](https://github.com/oleksiy5/ckad/files/10367628/ng1.txt)

[ng2.txt](https://github.com/oleksiy5/ckad/files/10367632/ng2.txt)

`k expose deploy ng1`

`k expose deploy ng2`

`k get svc`

`curl <ip svc>:<port>/foo`

`curl <ip svc>:<port>/boo`

_create ingress_

> kubectl create ingress NAME --rule=host/path=service:port[,tls[=secret]]

> kubectl create ingress simple --rule="foo.com/bar=svc1:8080,tls=my-cert"

> apiVersion: networking.k8s.io/v1
> kind: Ingress
> metadata:
>   name: simple-fanout-example
> spec:
>   rules:
>   - host: foo.bar.com
>     http:
>       paths:
>       - path: /foo
>         pathType: Prefix
>         backend:
>           service:
>             name: service1
>             port:
>               number: 4200
>       - path: /bar
>         pathType: Prefix
>         backend:
>           service:
>             name: service2
>             port:
>               number: 8080

_help_

![obraz](https://user-images.githubusercontent.com/17309300/211177154-62af50ae-7a77-4d3e-a867-fa1ca88bf7a0.png)


[ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

# resourcequotas

_help_

[resource-quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)

# customresourcedefinitions

[custom-resource-definitions](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)

# hpa

[hpa](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)


to do << below scren doing it based on training

https://medium.com/bb-tutorials-and-thoughts/practice-enough-with-these-questions-for-the-ckad-exam-2f42d1228552 

https://github.com/dgkanatsios/CKAD-exercises

https://skillcertpro.com/product/certified-kubernetes-application-developer-ckad-exam-questions/ 

![obraz](https://user-images.githubusercontent.com/17309300/211137160-9776f657-7bbd-41c5-8460-f08e07fc0712.png)
