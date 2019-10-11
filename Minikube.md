
Minikube allows you to have a k8s cluster with either docker, containerd, or
cri-o. By default you will get docker as container runtime, but you can select
which by passing the env var `MINIKUBE_RUNTIME`, with either `docker`,
`containerd` or `cri-o`.

You can obtain a minikube cluster with:

    $> [..] BACKEND=minikube make minikube

You can deploy SUSE Cloud Foundry on top with:

    $> [..] BACKEND=minikube make all

And delete your minikube VM with:

    $> [..] BACKEND=minikube make clean

