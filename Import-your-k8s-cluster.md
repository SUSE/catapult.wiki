You can re-use an already running Kubernetes cluster in catapult, most of the make targets requires only a kubeconfig. 

Simply copy your kubeconfig into the build folder of the cluster:

    $> CLUSTER_NAME=<your-cluster-name> make buildir
    $> cp <your-kubeconfig> build<your-cluster-name>/

From now on you can call the other make targets regularly, by doing:

    $> CLUSTER_NAME=<your-cluster-name> make foo

As usual, if you want to do manual stuff, install `direnv`, and do

    $> cd build<your-cluster-name>
    $> direnv allow # loads all variables

and then `kubectl`, `cf` and the like.

## Deleting the setup

    $> CLUSTER_NAME=<your-cluster-name> make clean
    $> rm -rf build<your-cluster-name>

**Note** Since catapult doesn't know about the deployment of the cluster, you might need to delete it on your own.