# EKS

If you are running the make targets locally, be sure to have met the [[Local requirements]].

## Getting a EKS cluster configured for CAP

    $> BACKEND=eks make k8s

This target leverages [CAP-Terraform](https://github.com/SUSE/cap-terraform) to deploy a EKS cluster
prepared for CAP. The cluster comes with Helm/Tiller installed, RBACs and
a hostpath storageclass, yet the storageclass has for name `gp2`.

The target downloads all needed aws binaries and authenticator plugins and
sets them up in `buildir/*`.

Needs aws predefined env vars for credentials present (see https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html), e.g.:

```
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
AWS_DEFAULT_REGION=us-west-2
``` 

If you want to use existing credentials e.g. n your home directory, you can run

```
AWS_ACCESS_KEY_ID=$(grep aws_access_key_id ~/.aws/credentials | awk '{ print $3 }')
AWS_SECRET_ACCESS_KEY=$(grep aws_secret_access_key ~/.aws/credentials | awk '{ print $3 }')
AWS_DEFAULT_REGION=$(grep region ~/.aws/config | awk '{ print $3 }')
```


## Destroying the deployment of EKS

Since the infrastructure is living on EKS, instead of deleting the
corresponding `build` folder, please run:

    $> BACKEND=eks make clean


## Deploying EKS and CAP 2 on top

As helm is required to be version 3 for a CAP 2 deployment, but the helm version used in the terraform deployment is version 2, you need to upgrade the helm version for your cluster before you can deploy CAP 2.

This is done by creating a copy of the build dir for your cluster and updating the helm client in there
```
HELM_VERSION=v3.1.1 \
SCF_OPERATOR=true \
CLUSTER_NAME=<name for the copy of your original catapult created eks cluster> \
BACKEND=eks \
KUBECFG=<full path to the kubeconfig file of you existing catapult deployed eks cluster> \
make scf
``` 

## Deploying EKS and CAP 1.5 on top


**Note**: :construction: _manual steps required!_


Since cap-terraform gives us so far a cluster with storageclass named `gp2`, one would need to:

1. Deploy an eks cluster:

```
    $> BACKEND=eks make k8s
```

2. Get the charts and the `scf-config-values.yaml` file:

```
    $> BACKEND=eks make scf-chart scf-gen-config
```

3. Manually change the storageclass name from `persistent` to `gp2` in `buildeks/scf-config-values.yaml`

4. Install scf

```
    $> BACKEND=eks make scf-deploy
```

5. Since Ingress/domain of the EKS cluster is not set up, [work within the cluster by creating a pod containing `catapult`, and getting into it](https://github.com/SUSE/catapult/wiki/Running-options#cluster-terminal).