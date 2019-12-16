**Note** :construction: *Page under construction*

## Deployment parameters

This pages collects the Catapult parameters which tweaks deployment configurations.

## Catapult

- `BACKEND` (*string*): Specifies the backend to use (kind, minikube, caasp4os, ekcp)
- `CLUSTER_NAME` (*string*): String identifier for your cluster
- `CONFIG` (*string*): Full path to the [[Deployment file]]

## SCF

- `ENABLE_EIRINI` (*bool*): Enable or disable deployments with Eirini
- `SCF_CHART` (*string*): URL or local path to a chart (zip/tgz)
- `DEFAULT_STACK` (*string*): Specify a default stack to deploy
- `SCF_OPERATOR` (*bool*): Enable or disable deployments with [cf-operator](https://github.com/cloudfoundry-incubator/cf-operator)
- `AUTOSCALER` (*bool*): Enables or disable deployments with the Autoscaler feature flag
- `SCF_REPO` (*string*): It defines the SCF location. The `scf-build` target will clone the repository provided.
- `SCF_BRANCH` (*string*): Branch which catapult should checkout the source code of SCF

## Concourse
*Check [Concourse experimental deployment](https://github.com/SUSE/catapult/wiki/Experimental-deployments#deploy-a-cluster-with-concourse) for deployment notes*
- `LOCAL_ACCESS` (*bool*): If set to true, it will open a port-forward to connect to the concourse instance
- `CONCOURSE_USER` (*string*): Default concourse user
- `CONCOURSE_PASSWORD` (*string*): Specify a password for the CONCOURSE_USER
- `CONCOURSE_DRIVER` (*string*): Worker driver to use (btrfs, overlay)