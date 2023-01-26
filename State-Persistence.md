# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

# info
The access modes are:

    ReadWriteOnce – the volume can be mounted as read-write by a single node
    ReadOnlyMany – the volume can be mounted read-only by many nodes
    ReadWriteMany – the volume can be mounted as read-write by many nodes

In the CLI, the access modes are abbreviated to:

    RWO - ReadWriteOnce
    ROX - ReadOnlyMany
    RWX - ReadWriteMany



***

# exercises

***

How would you configure a StatefulSet to ensure that a specific pod always gets a specific hostPath for storage?

[ss.txt](https://github.com/oleksiy5/ckad/files/10506172/ss.txt)

`k set image statefulset my-statefulset my-container=nginx:1.17.0`, `#watch is after recreate pod name is the same`

***

Create a PV with a storage capacity of 1Gi and an access mode of ReadWriteOnce.

[pv.txt](https://github.com/oleksiy5/ckad/files/10506251/pv.txt)


***

Create a PVC that requests a storage capacity of 1Gi and an access mode of ReadWriteOnce. Bind the PVC to the PV created in exercise 1.

[pvc.txt](https://github.com/oleksiy5/ckad/files/10506267/pvc.txt)

***

Check the status of the PV and PVC created in exercises 1 and 2.

`k get pv`

`k get pvc`

***

Create a PVC that requests a specific hostPath on a Kubernetes node to be mounted.


***

Create pod, with PVC claim. Add file on pod and check it on specific direction on node.

[p.txt](https://github.com/oleksiy5/ckad/files/10506356/p.txt)

`k exec -it mypod -- sh`, `#add file`

`ssh <node name>`, `#find file`


***



***

sylabus:
https://nahuelhernandez.com/blog/kubernetes_application_developer_certification_notes/