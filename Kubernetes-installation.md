[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)

Docker desktop needs to be installed and a working version of docker running.

Then do the following

In your Hyper-V manager, open the Virtual switch manager, and add the following

> Primary Virtual Switch

> External network

Now you have a new network called Primary Virtual Switch

Make sure Kubernetes is not running on your Docker desktop app, and then check your folders if there is no ~/.minikube files in the direcotry.

If all is clear , run the following command:

`minikube start --vm-driver=hyperv --kubernetes-version="v1.10.11" --hyperv-virtual-switch="Primary Virtual Switch" --memory 2048`

If it ran correctly, the output should be something like this :

```
PS C:\WINDOWS\system32> minikube start --vm-driver=hyperv --kubernetes-version="v1.10.11" --hyperv-virtual-switch="Prima
ry Virtual Switch" --memory 2048
* minikube v1.1.1 on windows (amd64)
* Creating hyperv VM (CPUs=2, Memory=2048MB, Disk=20000MB) ...
* Configuring environment for Kubernetes v1.10.11 on Docker 18.09.6
* Pulling images ...
* Unable to pull images, which may be OK: pull command is not supported by kubeadm v1.10.11
* Launching Kubernetes ...
* Verifying: apiserver proxy etcd scheduler controller dns
* Done! kubectl is now configured to use "minikube"
```

You can now open your dashboard by typing the following command:

`> minikube dashboard`
 
This will open a web page with your Kubernetes cluster


**NB.Make sure the Kubernetes is not started on the docker desktop app**

[Back to the home page...](https://github.com/Roche-Olivier/Examples/wiki)


