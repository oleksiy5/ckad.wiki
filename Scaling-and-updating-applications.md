# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

# exercises

***
Scale a deployment: Create a deployment with a replica count of `1` and then use the `kubectl scale` command to increase the replica count to 3. Verify that the new pods are created and running.

_setup_

`k create deployment ng --image=nginx --replicas=1`

_solution_

`k scale deployment ng --replicas=3`

***

Update a deployment: Make a change to the container image of a deployment and then use the `kubectl set image` command to update the deployment. Verify that the pods are updated with the new image and that the application continues to function as expected.

`setup`

`k create deployment ng --image=nginx:1.16.0`

_solution_

`k set image  deploy/ng nginx=nginx:latest`

`k get deploy/ng -oyaml | grep -i image`

`k get po -oyaml | grep -i image`

***

Rollback a deployment: Use the `kubectl rollout undo` command to rollback a deployment to a previous revision. Verify that the pods are updated with the previous image and that the application continues to function as expected.

_solution_

`k rollout undo deployment ng`

`k get deploy/ng -oyaml | grep -i image`

`k get po -oyaml | grep -i image`

***

Autoscaling: Create a deployment and configure autoscaling based on CPU utilization. Use a load generator tool to increase the CPU utilization of the pods and verify that the replica count of the deployment increases as expected.

`k autoscale deployment ng --max=5 --cpu-percent=1`

`k get hpa`

***

Blue-green deployment: Create two identical deployments, one as the "blue" version and the other as the "green" version. Use a service to route traffic to the "blue" version. Then update the "green" version with a new image and use the service to route traffic to the "green" version. Verify that the update is successful and that the application continues to function as expected.

_explain_

To release a new version of your application with this strategy, you must maintain all live traffic in a blue environment while deploying code to a green environment. Test the new update in the green environment and, once you’re satisfied with the results, migrate all live traffic to the green environment and execute the actual release. [kubernetes-deployment-strategies-blue-green-canary ...](https://traefik.io/glossary/kubernetes-deployment-strategies-blue-green-canary/)

[setup.txt](https://github.com/oleksiy5/ckad/files/10486284/setup.txt)

[svc-blue.txt](https://github.com/oleksiy5/ckad/files/10489649/svc-blue.txt)

`k edit svc/svc-blue`, `# change selector from ng-blue to ng-green`

`while true; do curl 10.43.49.178; sleep 3;done`, `# for test`

***

Rolling deployment

after next https://nahuelhernandez.com/blog/kubernetes_application_developer_certification_notes/
to do https://medium.com/@ihernandezjr/the-ckad-exam-question-you-havent-seen-b434ba160093
https://www.briansdevblog.com/2021/06/ckad-prep-part-13-rolling-updates-rollbacks/ 
> Experiment with different values for maxUnavailable and maxSurge. For example, set maxUnavailable to 1 and maxSurge to 1, then observe how the rolling update process behaves. Next, set maxUnavailable to 50% and maxSurge to 25%, and observe the impact on the availability of your application.

...

> Use kubectl to set the maxUnavailable and maxSurge for a deployment and then simulate a failure by shutting down a node and see how it affects the rolling update process.

_explain_

A rolling deployment in Kubernetes is a deployment strategy that involves gradually updating the replicas of a deployment to a new version of the application, while ensuring that the application remains available throughout the process. The basic steps to implement a rolling deployment in Kubernetes are:

1.     Create a new Deployment for the updated version of your application.
1.     Use the kubectl rollout command to update the existing Deployment to use the new image or configuration.
1.     Monitor the status of the deployment using the kubectl rollout status command.
1.     Use the kubectl rollout undo command to roll back to the previous version of the application if necessary.

Here is an example of a rolling deployment using the kubectl command-line tool:

> `# Create a new deployment`
>
> `kubectl create deployment my-app --image=my-new-image`

> `# Update the existing deployment to use the new image`
>
> `kubectl set image deployment/my-app my-app=my-new-image`

> `# Monitor the status of the rollout`
>
> `kubectl rollout status deployment/my-app`

> `# Rollback to the previous version of the application`
>
> `kubectl rollout undo deployment/my-app`

You can also configure the `.spec.strategy.type` (_Recreate_ or _RollingUpdate_) in the Deployment resource to have more control over the rolling update process.
For example, you can configure the maximum number of pods that can be unavailable (_maxUnavailable _) or the maximum number of pods that can be updated at the same time (_maxSurge_). 

`.spec.strategy.rollingUpdate.maxUnavailable` is an optional field that specifies the maximum number of Pods that can be unavailable during the update process. The value can be an absolute number (for example, 5) or a percentage of desired Pods (for example, 10%). The absolute number is calculated from percentage by rounding down. The value cannot be 0 if .spec.strategy.rollingUpdate.maxSurge is 0. `The default value is 25%`.

For example, when this value is set to `30%`, the old ReplicaSet can be scaled down to `70%` of desired Pods immediately when the rolling update starts. Once new Pods are ready, old ReplicaSet can be scaled down further, followed by scaling up the new ReplicaSet, ensuring that the total number of Pods available at all times during the update is at least `70%` of the desired Pods.
Max Surge

`.spec.strategy.rollingUpdate.maxSurge` is an optional field that specifies the maximum number of Pods that can be created over the desired number of Pods. The value can be an absolute number (for example, 5) or a percentage of desired Pods (for example, 10%). The value cannot be 0 if MaxUnavailable is 0. The absolute number is calculated from the percentage by rounding up. The default value is `25%`.

For example, when this value is set to 30%, the new ReplicaSet can be scaled up immediately when the rolling update starts, such that the total number of old and new Pods does not exceed `130%` of desired Pods. Once old Pods have been killed, the new ReplicaSet can be scaled up further, ensuring that the total number of Pods running at any time during the update is at most `130%` of desired Pods.

[deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

***

Canary deployment: Create a deployment with a replica count of 1, then use the kubectl set image command to update the deployment with a new image. Gradually increase the replica count of the new image and verify that the application continues to function as expected.

_explain_

To implement canary deployment in Kubernetes, you can use a combination of Kubernetes features such as Deployments, Services, and Ingress. Here are the basic steps:

1.     Create a two Deployments (replicas=3 and replicas=1) for the canary version of your application (25/75 strategy).
1.     Create a Service that exposes this two Deployment based on label selector.
1.     Monitor the canary deployment.

[setup.txt](https://github.com/oleksiy5/ckad/files/10495975/setup.txt)


[svc25-75.txt](https://github.com/oleksiy5/ckad/files/10495976/svc25-75.txt)

`while true; do curl 10.43.176.16;sleep 0.5;done`, `#test`

