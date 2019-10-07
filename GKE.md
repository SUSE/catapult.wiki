
# GKE

If you are running the make targets locally, be sure to have met the [[Local requirements]].

## Getting a GKE cluster configured for CAP

    $> CLUSTER_NAME=yourgke GKE_CRED_JSON=<cred json file>
 make gke

This target leverages [CAP-Terraform](https://github.com/SUSE/cap-terraform) to deploy a GKE cluster
prepared for CAP. The cluster comes with Helm/Tiller installed, RBACs and
a hostpath storageclass.

The target downloads all needed aws binaries and authenticator plugins and
sets them up in buildir/*.

Needs aws credentials present (normally at `~/.aws/credentials`).

## Destroying the deployment of GKE

Since the infrastructure is living on GKE, instead of deleting the
corresponding `build` folder, please run:

    $> CLUSTER_NAME=yourgke GKE_CRED_JSON=<cred json file> make clean-gke


## Deploying GKE and CAP on top

Same procedure, but call:

    $> CLUSTER_NAME=yourgke GKE_CRED_JSON=<cred json file> make all-gke