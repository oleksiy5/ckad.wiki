# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)

# tip

`k describe pod/name | grep -C 5 -i request`


# q1

It is always useful to look at the resources your applications are consuming in a cluster. 

_Task_

From the pods running in namespace `stress` , write the name only of the pod that is consuming the most CPU to file /opt/KDOBG030l/pod.txt, which has
already been created.

## a2

`k top pods -n stress`

`echo <pod name> > stress`



.........................
https://www.dumpsolutions.com/CKAD-dumps/