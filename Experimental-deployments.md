
### Deploying with Diego

**Note** Currently this way of deployment isn't working

You need to disable eirini with: ```ENABLE_EIRINI=false```

    $> CHART_URL="https://s3.amazonaws.com/xxx.zip" \
    DOCKER_REGISTRY="my.private.registry" \
    DOCKER_ORG="my-org" \
    DOCKER_USERNAME="" \
    DOCKER_PASSWORD="" \
    ENABLE_EIRINI="false" \
    make all

### Deploying SCFv3 (with cf-operator)

Setting `SCF_OPERATOR=true` enables SCFv3 deployment.
You can also tweak the CHART_URL to point to a specific chart, it defaults to latest from `v3-develop` branch in the SCF repository.

    $> SCF_OPERATOR=true make all

### Deploying from private Docker registries

You need to specify the following environment variables when running the make target:

```
    DOCKER_REGISTRY="my.private.registry"
    DOCKER_ORG="my-org"
    DOCKER_USERNAME="xxxx"
    DOCKER_PASSWORD="xxxx"
```

### Building and running SCF from source against a stemcell

    $> DOCKER_OPTS="-e FISSILE_STEMCELL=registry.some.org/org/fissile-stemcell:latest" make kind build-scf-from-source

## Deploying Eirini release from CF

    $> KIND_APIVERSION=kind.sigs.k8s.io/v1alpha3  KIND_VERSION=v0.4.0 make kind setup eirini-release
