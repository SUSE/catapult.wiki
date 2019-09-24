You can re-use an already running Kubernetes cluster in bkindwscf, most of the make targets requires only a kubeconfig. 

Simply copy your kubeconfig into the build folder of the cluster:

    $> CLUSTER_NAME=<your-cluster-name> make buildir
    $> cp <your-kubeconfig> build<your-cluster-name>/

From now on you can call the other make targets regularly, by doing:

    $> CLUSTER_NAME=<your-cluster-name> make foo


## Deleting the setup

    $> CLUSTER_NAME=<your-cluster-name> make clean
    $> rm -rf build<your-cluster-name>

**Note** Since bkindwscf doesn't know about the deployment of the cluster, you might need to delete it on your own.