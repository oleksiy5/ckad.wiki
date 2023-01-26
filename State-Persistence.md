# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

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
Increase the storage capacity of the PV created in exercise 1 to 2Gi and verify the change.
***
Create a PVC that requests a specific hostPath on a Kubernetes node to be mounted.
***
Create a PVC that requests a specific subPath within a PV to be mounted.
***
Create a PVC that requests a specific subPath within a PV to be mounted and also configure a specific access mode and storage capacity.
***
Troubleshoot an issue where a PVC is not being bound to a PV.
***
Troubleshoot an issue where a pod using a PVC is unable to access the data stored on the PV.
***
Create a StatefulSet that uses a PVC to provide persistent storage for its pods, and ensure that a specific pod always gets a specific ***
subPath within the PV.

***

sylabus:
https://nahuelhernandez.com/blog/kubernetes_application_developer_certification_notes/