Welcome to the wiki!

**catapult** manages the deployment lifecycle of CAP in various Kubernetes backends. 

# Description
It aims to reproduce local environment in other platforms, mostly for development, demos and QA. Allows to control remote backends and replicate the deployments.
 
Uses kind (or caasp, minikube, ...) to spin up a local kubernetes cluster from your Docker host with SCF, and comes also with a docker image to handle oneline deployments.

It can be used in a CI, and allows deployment of CAP in other platform as well (caasp,  minikube).


# Cookbook

* [[First steps]]
* [[Run in Docker]]
* [[Stratos]]

## Advanced topics!

* [[Running options]]
* [[Running SCF tests]] 
* [[Build and run SCF]]
* [[Build stemcells]]
* [[Implementation]]

# Deployment setups

* [[Local requirements]]
* [[Manage multiple clusters]]
* [[Deploy an helm chart from an URL]]
* [[Experimental deployments]]

## Backends

The default backend is `kind`. For all backends, one can do:

    $> BACKEND=caasp4os make k8s
    $> BACKEND=caasp4os make all
    $> BACKEND=caasp4os make clean

For specifics, see:

* [[Minikube]]
* [[Caasp]]
* [[GKE]]
* [[EKS]]
* [[Deployments in EKCP]]
* [[Import your k8s cluster]]
