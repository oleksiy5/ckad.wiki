# pv, pvc
### Q1
Create PV called `log-vol`. It should make use of a `storage class` name `manual`. It should use `RWX `at the access mode and have a size of `1Gi`. The volume should use the hostPath `/opt/volume/nginx`.

Next, create a PVC called `log-cla` requesting minimum of `200Mi` of storage. This PVC should bind to `log-vol` .

Mount this in a pod called log at the location `/var/www/nginx`. This pod should use the image `nginx:alpine` . 
### A1

> apiVersion: v1
> kind: PersistentVolume
> metadata:
>   name: log-vol
> spec:
>   capacity:
>     storage: 1Gi
>   volumeMode: Filesystem
>   accessModes:
>    
[New Text Document (2).txt](https://github.com/oleksiy5/ckad/files/10305706/New.Text.Document.2.txt)
 - ReadWriteMany
>   storageClassName: manual

...