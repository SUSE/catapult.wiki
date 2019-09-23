Simply do:

    $> CLUSTER_NAME=<your-cluster-name> make buildir
    $> cp <your-kubeconfig> build<your-cluster-name>/

From then on you can call the other make targets regularly, by doing:

    $> CLUSTER_NAME=<your-cluster-name> make foo


## Deleting the setup

    $> rm -rf build<your-cluster-name>

Since bkindwscf doesn't know about the deployment of the cluster, you will need to delete it on your own.