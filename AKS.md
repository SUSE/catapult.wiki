# :construction: WIP!!!!!1one :construction: 

WIP: it may not deploy correctly.

# AKS

If you are running the make targets locally, be sure to have met the [[Local requirements]].

## Getting a AKS cluster configured for CAP

    $> BACKEND=aks \
       AZURE_DNS_JSON=<abs path to a json containing the principal creds able to change DNS zones> \
       AZURE_RESOURCE_GROUP=<your personal resource group in azure> \
       AZURE_DNS_RESOURCE_GROUP=susecap-domain \
       make k8s

This target leverages [CAP-Terraform](https://github.com/SUSE/cap-terraform) to deploy an AKS cluster
prepared for CAP. 

The target downloads all needed azure-cli binaries and sets them up in `buildir/*`.

Needs the usual Azure credentials present as env vars (to find them, create an auth token, called principal, in Azure UI). You can build a file to source previous to using catapult. Eg:
```
$ cat set-az-env.sh
export ARM_CLIENT_ID=bad65db-dead-beef-deed-badb5adb65
export ARM_CLIENT_SECRET=deaddead-beed-deed-324d-23423d2as3
export ARM_TENANT_ID=asdasd-deed-dede-aabdb-7867657657a8bad
export ARM_SUBSCRIPTION_ID=f892734897-4352-adbd-adbd-76ab7d67b575d
export TF_VAR_client_id=$ARM_CLIENT_ID
export TF_VAR_client_secret=$ARM_CLIENT_SECRET
```

```
$ cat set-az-env.sh
export AZURE_TENANT_ID=bad65db-dead-beef-deed-badb5adb65
export AZURE_PASSWORD=deaddead-beed-deed-324d-23423d2as3
export AZURE_TENANT_ID=asdasd-deed-dede-aabdb-7867657657a8bad
export AZURE_APP_ID=f892734897-4352-adbd-adbd-76ab7d67b575d
```

## Destroying the deployment of AKS

Since the infrastructure is living on AKS, instead of deleting the
corresponding `build` folder, please run:

    $> BACKEND=aks \
       AZURE_DNS_JSON=<abs path to a json containing the principal creds able to change DNS zones> \
       AZURE_RESOURCE_GROUP=<your personal resource group in azure> \
       AZURE_DNS_RESOURCE_GROUP=susecap-domain \
       make k8s


## Deploying AKS and CAP on top

Same procedure, but call `make all`

