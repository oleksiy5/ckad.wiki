# ref

[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[playground](https://killercoda.com/killer-shell-ckad/scenario/playground)

[cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

***

First, you would create a Role that defines the set of actions that can be performed on a specific resource. For example, you might create a Role named pod-reader that allows users to view, but not modify, pods in the default namespace:

[role.txt](https://github.com/oleksiy5/ckad/files/10507239/role.txt)

Next, you would create a RoleBinding that binds the Role to a specific user or group of users. For example, you might create a RoleBinding named read-pods that binds the pod-reader role to the developers group:

`k create serviceaccount my`

[rolebinding.txt](https://github.com/oleksiy5/ckad/files/10507536/rolebinding.txt)


[pp.txt](https://github.com/oleksiy5/ckad/files/10507592/pp.txt)
