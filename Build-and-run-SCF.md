:construction:  In progress


### Building and running SCF from source against a stemcell

    $> BACKEND=kind DOCKER_OPTS="-e FISSILE_STEMCELL=registry.some.org/org/fissile-stemcell:latest" \
                   make k8s scf-build