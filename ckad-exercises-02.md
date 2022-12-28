# ref
[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

# q1
Deploy a pod name `nginx01` using the `nginx:alpine` image. 

## a2

`k run nginx01 --image=nginx:alpine --restart=Never`