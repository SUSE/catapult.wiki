# :construction: WORK IN PROGRESS at add-eks-v2 branch


# EKS

If you are running the make targets locally, be sure to have met the [[Local requirements]].

## Getting a EKS cluster configured for CAP

    $> BACKEND=eks make eks

This target leverages [CAP-Terraform](https://github.com/SUSE/cap-terraform) to deploy a EKS cluster
prepared for CAP. The cluster comes with Helm/Tiller installed, RBACs and
a hostpath storageclass, yet the storageclass has for name `gp2`.

The target downloads all needed aws binaries and authenticator plugins and
sets them up in buildir/*.

Needs aws credentials present (normally at `~/.aws/credentials`).

## Destroying the deployment of EKS

Since the infrastructure is living on EKS, instead of deleting the
corresponding `build` folder, please run:

    $> BACKEND=eks make clean


## Deploying EKS and CAP on top

Since cap-terraform gives us so far a cluster with storageclass named `gp2`, one would need to:

1. Deploy an eks cluster:

```
    $> BACKEND=eks make eks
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