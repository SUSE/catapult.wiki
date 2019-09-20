### Building and running SCF from source against a stemcell

    $> DOCKER_OPTS="-e FISSILE_STEMCELL=registry.some.org/org/fissile-stemcell:latest" \
                   make kind build-scf-from-source
