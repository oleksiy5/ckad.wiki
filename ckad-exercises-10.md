# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)


# q1

Create a deployment called `web` with image `nginx`, label `tire:front` and `2` replicas. Expose deployment as a `NodePort` service with named `frontsvc`, port `80` and NodePort `30083`.

## a1

`k create deploy web --image=nginx --replicas=2`

`k label deploy/web tire=front`

`k describe deploy/web | grep -C 2 -i labels`

`k expose deploy/web --name=frontsvc --port=80 --type=NodePort --dry-run=client -oyaml > svc.txt`

> `apiVersion: v1`
> `kind: Service`
> `metadata:`
>   `creationTimestamp: null`
>   `labels:`
>     `app: web`
>     `tire: front`
>   `name: frontsvc`
> `spec:`
>   `ports:`
>   `- port: 80`
>     `nodePort: 30083`
>     `protocol: TCP`
>     `targetPort: 80`
>   `selector:`
>     `app: web`
>   `type: NodePort`
> `status:`
>   `loadBalancer: {}`
..
.........................
next
https://www.youtube.com/watch?v=ANeK9cYZDwE
https://www.dumpsolutions.com/CKAD-dumps/
