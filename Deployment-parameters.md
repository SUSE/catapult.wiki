**Note** :construction: *Page under construction*

## Deployment parameters

This pages collects the Catapult parameters which tweaks deployment configurations.

## Catapult

- `BACKEND` (*string*): specifies the backend to use (kind, minikube, caasp4os, ekcp)
- `CLUSTER_NAME` (*string*): string identifier for your cluster
- `CONFIG` (*string*): full path to a json config file which can be used to store the Deployments parameters (here defined)


## SCF

- `ENABLE_EIRINI` (*bool*): enable or disable deployments with Eirini
- `SCF_CHART` (*string*): URL or local path to a chart (zip/tgz)
- `DEFAULT_STACK` (*string*): specify a default stack to deploy

## Concourse

