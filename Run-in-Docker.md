
You can avoid to run all those jibberish (only if you don't care of your docker environment!) and have the same deployment using the catapult docker image with:

    $> docker run -v /var/run/docker.sock:/var/run/docker.sock -ti --rm splatform/catapult:latest dind

This will give you after a bit of waiting time a full bootstrapped SCF cluster, without any requirement except Docker.

Default user/pass: ```admin/password```

### From the docker image

You can build locally a docker image with catapult:

    $> make image

Or you can use the docker image already built to start a cluster:

    $> docker run -v /var/run/docker.sock:/var/run/docker.sock --rm -ti splatform/catapult:latest dind

To teardown:

    $> docker run -v /var/run/docker.sock:/var/run/docker.sock --rm -ti splatform/catapult:latest force-clean

You can provide the same options as running it locally, but you have to pass the environment variables with ```-e``` prefixed.  e.g. ``` docker run -e CHART_URL=xxx -v /var/run/docker.sock:/var/run/docker.sock --rm -ti splatform/catapult:latest kind docker-kubeconfig chart gen-config setup scf```