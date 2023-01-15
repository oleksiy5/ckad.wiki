# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)


***

# Services and Networking (13%)

> Create an nginx pod with a yaml file with label my-nginx and expose the port 80

`k run nginx --image=nginx --port=80 --labels=app=my-nginx --dry-run=client -oyaml > pod.txt`

> Create the service for this nginx pod with the pod selector app: my-nginx

`k expose po nginx --dry-run=client -oyaml > svc.txt`

[svc.txt](https://github.com/oleksiy5/ckad/files/10419345/svc.txt)

> Find out the label of the pod and verify the service has the same label

`k get po --show-labels`

`k get svc -o wide`

> Delete the service and create the service again with type NodePort

`k delete svc/nginx`

`k expose po/nginx --name=nginx  --port=80 --type=NodePort --dry-run=client -oyaml > svc.txt`

[svc.txt](https://github.com/oleksiy5/ckad/files/10419350/svc.txt)

> Create the temporary busybox pod and hit the service. Verify the service that it should return the nginx page index.html

`k run bb6 -it --rm --image=busybox -- sh`

`wget -qO- <svc ip>:80`

> Create a NetworkPolicy which denies all ingress traffic

[np.txt](https://github.com/oleksiy5/ckad/files/10419378/np.txt)


https://dev.to/vijaydaswani/ckad-exam-practice-exercise-services-and-networking-2o8a
