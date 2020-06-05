Catapult has the `kubecf-build` target that can be used to build and deploy KubeCF.

The targets accepts additional parameters:

- `SCF_REPO`, defaults to `SUSE/kubecf`
- `SCF_BRANCH`, defaults to `develop`
- `SCF_LOCAL`, defaults to unset


## KubeCF

### Build and run KubeCF

    $> SCF_REPO=https://github.com/SUSE/kubecf \
       SCF_BRANCH=master \
       make k8s kubecf-build

### Build and run kubecf from local checkout with whatever changes
    $> ENABLE_EIRINI=true \
       SCF_LOCAL=<abs path to your kubecf repo> \
       make k8s kubecf-build

### Build and run kubecf with Eirini

    $> ENABLE_EIRINI=true \
       SCF_REPO=https://github.com/SUSE/kubecf \
       SCF_BRANCH=master \
       make k8s kubecf-build

### Build and run kubecf from specific branch
    $> ENABLE_EIRINI=true \
       SCF_REPO="https://github.com/SUSE/kubecf" \
       SCF_BRANCH=<foo> \
       make k8s kubecf-build

## SCF

### Build and run SCFv1 from source against a stemcell

    $> BACKEND=kind \
       DOCKER_OPTS="-e FISSILE_STEMCELL=registry.some.org/org/fissile-stemcell:latest" \
       make k8s scf-build
