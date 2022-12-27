# pv, pvc
### Q1
Create PV called `log-vol`. It should make use of a `storage class` name `manual`. It should use `RWX `at the access mode and have a size of `1Gi`. The volume should use the hostPath `/opt/volume/nginx`.

Next, create a PVC called `log-cla` requesting minimum of `200Mi` of storage. This PVC should bind to `log-vol` .

Mount this in a pod called `log` at the location `/var/www/nginx`. This pod should use the image `nginx:alpine` . 
### A1
[pv.txt](https://github.com/oleksiy5/ckad/files/10305757/pv.txt) << [help](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

[pvc.txt](https://github.com/oleksiy5/ckad/files/10305785/pvc.txt)

`k run log --image=nginx:alpine --restart=Never --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10305868/pod.txt)
