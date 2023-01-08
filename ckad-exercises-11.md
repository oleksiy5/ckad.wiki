# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)

# ingress
[ng1.txt](https://github.com/oleksiy5/ckad/files/10367628/ng1.txt)
[ng2.txt](https://github.com/oleksiy5/ckad/files/10367632/ng2.txt)

`k create configmap cm-ng --from-literal=key1=foo --from-literal=key2=boo`
        volumeMounts:
          - name: mnt
            mountPath: /usr/share/nginx/html/index.html
            subPath: key1
      volumes:
      - name: mnt
        configMap:
          name: cm-ng

ech 'foo' > /usr/share/nginx/html/foo

/usr/share/nginx/html/foo

/usr/share/nginx/html/boo

`k create deployment ng1 --image=nginx --replicas=3 --port=80`

`k expose deployment ng1`

`k create deployment ng2 --image=nginx --replicas=3 --port=80`

`k expose deployment ng2`

`k get svc`

`curl <ip svc>:<port> | grep -i h1`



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
