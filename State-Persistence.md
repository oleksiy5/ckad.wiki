# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

# exercises

***

How would you configure a StatefulSet to ensure that a specific pod always gets a specific hostPath for storage?
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: my-statefulset
spec:
  serviceName: my-service
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-container
        image: my-image
        volumeMounts:
        - name: storage
          mountPath: /data
      volumes:
      - name: storage
        hostPath:
          path: /data/my-statefulset
  volumeClaimTemplates:
  - metadata:
      name: storage
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi

***
 
Explain the difference between a Deployment and a StatefulSet in Kubernetes. How would you use a StatefulSet to ensure that a specific pod always gets a specific hostPath for storage?
    How would you use Persistent Volumes and Persistent Volume Claims in Kubernetes to provide storage for a StatefulSet?
    How would you use a ConfigMap to store database configuration information for a StatefulSet running a database service?
    How would you use Kubernetes to create a highly available, stateful application that uses a shared storage volume for data persistence?

    How would you configure a StatefulSet to ensure that data is not lost when a pod is rescheduled?
    How would you use Kubernetes to ensure that data is replicated between multiple pods in a StatefulSet?
    How would you use Kubernetes to configure a storage class for a StatefulSet?
    How would you use Kubernetes to manage backups and restores for a StatefulSet?
    How would you use Kubernetes to perform a rolling update on a StatefulSet while maintaining data persistence?
    How would you use Kubernetes to implement a disaster recovery plan for a StatefulSet?
    How would you use Kubernetes to troubleshoot and diagnose issues with data persistence in a StatefulSet?
    How would you use Kubernetes to scale a StatefulSet and ensure that data is not lost during the process?
    How would you use Kubernetes to ensure that data is encrypted at rest for a StatefulSet?

sylabus:
https://nahuelhernandez.com/blog/kubernetes_application_developer_certification_notes/