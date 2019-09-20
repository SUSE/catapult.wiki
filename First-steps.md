
Clone this repository locally:

    $> git clone https://github.com/SUSE/bkindwscf

We will try to have a deployment of [SCF](https://github.com/SUSE/scf) locally, by just using docker in our host machine.

The following commands assumes to be run inside `bkindwscf/`. When you create a new cluster, by default a new ```build<clustername>/``` directory will be created inside, after the kubernetes cluster is up and ready.

In case you don't specify any `CLUSTER_NAME`, it will set it as `kind` by default.

_**Example of usage:**_ 

    $> pushd bkindwscf
    $> make ...
    $> KUBECONFIG=build/kubeconfig kubectl get pods ...


Deploying [SCF](https://github.com/SUSE/scf) from the latest public chart is as simple as:

    $> pushd bkindwscf
    $> make all

At the end of the process, you should be already logged in CloudFoundry and be able to `cf push`.

In any case, you can login

    $> make login

or source the envrc if you want to interact with your cluster manually (e.g. running `kubectl` commands)

    $> source buildkind/.envrc
    ...
    $> source build<clustername>/.envrc