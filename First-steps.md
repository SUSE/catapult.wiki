
Clone this repository locally:

    $> git clone https://github.com/SUSE/bkindwscf

We will try to have a deployment of [SCF](https://github.com/SUSE/scf) locally, by just using docker in our host machine.

The following commands assumes to be run inside `bkindwscf/`. When you create a new cluster, by default a new ```build<clustername>/``` directory will be created inside, after the kubernetes cluster is up and ready.

**Note** In case you don't specify any `CLUSTER_NAME`, it will set it as `kind` by default. Remember to carry on the `CLUSTER_NAME` environment variable in all the make targets you run, as each one will be executed on the context of the specified cluster.

_**Example of usage:**_ 

    $> pushd bkindwscf
    $> CLUSTER_NAME=test1 make kind
    $> CLUSTER_NAME=test2 make clean
    $> CLUSTER_NAME=test3 make all smoke

Deploying [SCF](https://github.com/SUSE/scf) from the latest public chart is as simple as:

    $> pushd bkindwscf
    $> make all

At the end of the process, you should be already logged in CloudFoundry and be able to `cf push`.

In any case, you can login

    $> [..] make login

or source the envrc if you want to interact with your cluster manually (e.g. running `kubectl` commands)

    $> source buildkind/.envrc
    ...
    $> source build<clustername>/.envrc
    $> kubectl get pods ...

Your kubeconfig will be in `buildkind/kubeconfig`

To try out your SCF install, you can push a sample app by

    $> [..] make sample

Now that we have tried a local deployment, check out in the wiki how it can be used to drive deployments on remote backends as well (e.g. caasp)!