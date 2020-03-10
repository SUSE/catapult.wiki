Welcome to the wiki!

**catapult** manages the deployment lifecycle of CAP in various Kubernetes backends. 

# Description
It aims to reproduce local environment in other platforms, mostly for development, demos and QA. Allows to control remote backends and replicate the deployments.
 
Uses kind (or caasp, minikube, GKE...) to spin up a local kubernetes cluster from your Docker host with SCF, and comes also with a docker image to handle oneline deployments.

Given that it has defined states and is non-interactive, it's well suited in a CI.

# Cookbook

* [[First steps]]
* [[Run in Docker]]
* [[Catapult web]]

## Advanced topics!

* [[Running options]]
* [[Deployment parameters]]
* [[Deployment file]]
* [[Running SCF tests]]
* [[Build and run SCF]]
* [[Build stemcells]]
* [[Architecture and implementation]]
* [[Stratos]]

# Deployment setups

* [[Local requirements]]
* [[Manage multiple clusters]]
* [[Deploy an scf helm chart from a URL]]
* [[Experimental deployments]]
* [[Creating clusters for pipelines]]

## Backends

The default backend is `kind`. For all backends, one can do:

    $> BACKEND=<backend name> make k8s
    $> BACKEND=<backend name> make all
    $> BACKEND=<backend name> make clean

For specifics, see:

* [[Minikube]]
* [[Caasp]]
* [[GKE]]
* [[EKS]]
* [[EKCP]]
* [[Backend "imported"]]
