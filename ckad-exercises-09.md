# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)


# q1
NEW QUESTION 3
Exhibit:
Context
A container within the poller pod is hard-coded to connect the nginxsvc service on port90 . As this port changes to5050 an additional container needs to be added
to the poller pod which adapts the container to connect to this new port. This should be realized as an ambassador container within the pod.
Task
• Update the nginxsvc service to serve on port5050.
• Add an HAproxy container named haproxy bound to port90 tothe poller pod and deploy the enhanced pod. Use the image haproxy and inject the configuration
located at /opt/KDMC00101/haproxy.cfg, with a ConfigMap named haproxy-config, mounted into the container so that haproxy.cfg is available at
/usr/local/etc/haproxy/haproxy.cfg. Ensure that you update the args of the poller container to connect to localhost instead of nginxsvc so that the connection is
correctly proxied to the new service endpoint. You must not modify the port of the endpoint in poller's args . The spec file used to create the initial poller pod is
available in /opt/KDMC00101/poller.yaml
A. Mastered
B. Not Mastered
Answer: A
Explanation:
Solution: apiVersion: apps/v1 kind: Deployment metadata:
name: my-nginx spec:
selector: matchLabels: run: my-nginx replicas: 2 template: metadata: labels:
run: my-nginx spec: containers:
- name: my-nginx image: nginx ports:
- containerPort: 90
This makes it accessible from any node in your cluster. Check the nodes the Pod is running on: kubectl apply -f ./run-my-nginx.yaml
kubectl get pods -lrun=my-nginx -o wide
NAME READY STATUS RESTARTS AGE IP NODE
my-nginx-3800858182-jr4a2 1/1 Running 0 13s 10.244.3.4 kubernetes-minion-905m
my-nginx-3800858182-kna2y 1/1 Running 0 13s 10.244.2.5 kubernetes-minion-ljyd Check your pods' IPs:
kubectl get pods -lrun=my-nginx -o yaml | grep podIP podIP: 10.244.3.4
podIP: 10.244.2.5

## a1

..
.........................
next
https://www.dumpsolutions.com/CKAD-dumps/

now [Linux Foundation Transcender CKAD vce 2022-Dec-12 By Jerry 12](https://www.dumpsolutions.com/Linux%20Foundation-dumps/linux.foundation.transcender.ckad.vce.2022-dec-12.by.jerry.12q.vce.pdf.html)
log
[Linux Foundation Certshared CKAD vce 2022-Dec-21 By Porter 25q](https://www.dumpsolutions.com/Linux%20Foundation-dumps/linux.foundation.certshared.ckad.vce.2022-dec-21.by.porter.25q.vce.pdf.html)