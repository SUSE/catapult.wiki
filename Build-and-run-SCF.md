:construction:  In progress


### Building and run SCFv1 from source against a stemcell

    $> BACKEND=kind DOCKER_OPTS="-e FISSILE_STEMCELL=registry.some.org/org/fissile-stemcell:latest" \
                   make k8s scf-build

### Build and run kubecf

    $> SCF_REPO=https://github.com/SUSE/kubecf SCF_OPERATOR=true SCF_BRANCH=master make k8s scf-build