
# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

[artifacthub.io](https://artifacthub.io)

***

_Helm Architecture_

![obraz](https://user-images.githubusercontent.com/17309300/216876726-7b361f30-ddb0-4886-a13a-5df16b6e92e2.png)

_Helm Install_

`curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3`

`chmod 700 get_helm.sh`

`./get_helm.sh`

`alias h=helm`

`alias c=clear`

***

Add a chart repository. Find a chart to install. Install a Helm chart.

`helm repo add bitnami https://charts.bitnami.com/bitnami`

`helm repo list`

`helm search repo nginx`

`h show chart bitnami/nginx`

`h install web bitnami/nginx`

`helm ls`

`h ls -n default`

***

See a list of installation. Upgrade the release from prev. task. Install a new chart which 2 replicas. Deleta all of installation.

`h list`

`h install web3 bitnami/nginx --version 12.0.1`

`h search repo nginx --versions`

`h upgrade web3 bitnami/nginx --version 13.2.23`

***

Create a new release named q20 of chart `bitnami/apache`, make sure it has `2` replicas.

`h show values bitnami/apache`

`h show values bitnami/apache | grep -i replicaCount`

`h install q20 bitnami/apache --set replicaCount=2`

***

Delete the installations.

`h ls`

`h uninstall q20`

***

Play with chart.

`git clone https://github.com/devopsjourney1/helm-webapp`

`cd helm-webapp`

`helm create webapp1`

`helm install web webapp1/`

`helm ls`

`vim values.yaml`, `#change replicaCount parameter`

`helm upgrade web webapp1/  --values webapp1/values.yaml`

`helm ls`

`helm history web`

`helm upgrade web webapp1/  --values webapp1/Chart.yaml`

[pvc.txt](https://github.com/oleksiy5/ckad/files/10610211/pvc.txt)

`vim helm-webapp/webapp1/templates/deployment.yaml`, `#add pvc`

`helm upgrade web webapp1/  --values webapp1/values.yaml`

`k exec -it <podname> -- sh`, `#cd mount path, add file`

`# remove pod, add new and check is file in PVC exists`

`helm uninstall web1`

***

Install nginx , upgrade values.

`h repo add bitnami https://charts.bitnami.com/bitnami`

`helm search repo nginx --versions`

`h install web bitnami/nginx --version 13.2.9`

`h show chart bitnami/nginx --version 13.2.9`

`h show values bitnami/nginx`

`h show values bitnami/nginx | grep -i replicaCount:`

`h upgrade web bitnami/nginx --set replicaCount=5`

`h get values web`

*** 

Create helm chart template. Configure apache image (v `2.4.54`), and service. Add PV and PVC. Attach PVC to `apache` pod. 
Then upgrade version apache to `2.4.55`. After that rollback it.

`h create myweb`

![obraz](https://user-images.githubusercontent.com/17309300/217710850-b71641ec-dd7a-4fa4-aab5-addadc1865b5.png)

[bitnami/apache](https://artifacthub.io/packages/helm/bitnami/apache)

`h install ap myweb/`, `#check version`

`cp myweb myweb2 -r`, `change version from ..54 to ..55`

`h upgrade ap myweb2/`

`h rollback ap 2`

[myweb.tar](https://github.com/oleksiy5/ckad/blob/main/myweb.tar), [myweb2.tar](https://github.com/oleksiy5/ckad/blob/main/myweb2.tar)

***

Take Chart from exercises above, then use it to upload `nginx` on clusetr. Install and check is SVC response if not, try to fix it and upgrade release.
After that add to chart init container `busybox` which change file `index.html` to tekst `Im from initCont :), v.2.1`, place this tasks on new variable on `values.yaml`.

[myweb3.tar](https://github.com/oleksiy5/ckad/blob/main/myweb3.tar)
 
***

Modyfy Chart from exercises above added config map with pair `k2=v2`. Then:

/1/ add this values to `env` variable into pod. 

[myweb4.tar](https://github.com/oleksiy5/ckad/blob/main/myweb4.tar)

/2/ mount cm to values 

/3/ update values from `v2` to `v22` in cm and check inside pod if this values changed.

[myweb5.tar](https://github.com/oleksiy5/ckad/blob/main/myweb5.tar)

***

Do the same exercise but with `secret`.

[myweb6.tar](https://github.com/oleksiy5/ckad/blob/main/myweb6.tar)


then create my own chart
https://www.youtube.com/watch?v=jUYNS90nq8U



https://www.youtube.com/watch?v=w51lDVuRWuk << charts 

***
***
https://www.youtube.com/watch?v=0-tjtenw5xI&list=PLfeid9nyFRy96tGhBXeSvHlSCEXyc4wwo&index=13
***

syllabus:

    Core Concepts: Understand the basic concepts of Kubernetes, including pods, services, and replication controllers.

    Configuration: Create and manage config maps and secrets.

    Multi-Container Pods: Understand how to use multi-container pods to deploy and manage multiple containers in a single pod.

    Observability: Monitor applications using Kubernetes built-in tools like logs, metrics, and health checks.

    Pod Design: Design and create pods that are scalable, resilient, and maintainable.

    Services & Networking: Understand how to create and manage services and network policies in Kubernetes.

    State Persistence: Understand how to use persistent volumes and persistent volume claims to store data in a Kubernetes cluster.

    Scheduling: Understand how to schedule pods and resources in a Kubernetes cluster.

    Security: Understand Kubernetes security best practices and how to secure a cluster.

ten punkt z security to do ...  

https://nahuelhernandez.com/blog/kubernetes_application_developer_certification_notes/