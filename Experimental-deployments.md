
### Deploying with Diego

**Note**: Kind/EKCP usage - Make sure that the host has swapaccounting enabled

You need to disable eirini with: ```ENABLE_EIRINI=false```

    $> [...] ENABLE_EIRINI=false make all

### Deploy a cluster with Concourse

    $> [...] CLUSTER_NAME=concourse make k8s module-extra-concourse

### Deploying SCFv3 (with cf-operator)

Setting `SCF_OPERATOR=true` enables SCFv3 deployment.
You can also tweak the SCF_CHART to point to a specific chart, it defaults to latest from `v3-develop` branch in the SCF repository.

    $> [...] SCF_OPERATOR=true make all

### Deploying from private Docker registries

You need to specify `DOCKER_REGISTRY`,`DOCKER_ORG`,`DOCKER_USERNAME` and `DOCKER_PASSWORD` environment variables when running the make target, for example:

    $> [...] DOCKER_PASSWORD="xxxx" \
             DOCKER_USERNAME="xxxx" \
             DOCKER_ORG="my-org" \
             DOCKER_REGISTRY="my.private.registry" \
             make all

### Deploying Eirini release from CF

    $> KIND_APIVERSION=kind.sigs.k8s.io/v1alpha3 \
       KIND_VERSION=v0.4.0 \
       make kind module-experimental-eirini_release
