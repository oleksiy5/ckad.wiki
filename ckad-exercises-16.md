# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

https://kubernetes.courselabs.co/

***

# Role and RoleBinding API spec

> apiVersion: rbac.authorization.k8s.io/v1
> kind: Role
> metadata:
>   name: pod-viewer
>   namespace: default 
> rules:
> - apiGroups: [""]
>   resources: ["pods"]
>   verbs: ["get", "list"]