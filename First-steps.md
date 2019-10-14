
**ATTENTION** If you are running catapult locally, be sure to have met the [[Local requirements]].

Clone this repository locally:

    $> git clone https://github.com/SUSE/catapult

We will try to have a deployment of [SCF](https://github.com/SUSE/scf) locally, by just using docker in our host machine.

The following commands assumes to be run inside `catapult/`. When you create a new cluster, by default a new ```build<clustername>/``` directory will be created inside, after the kubernetes cluster is up and ready.

Deploying [SCF](https://github.com/SUSE/scf) from the latest public chart is as simple as:

    $> pushd catapult
    $> make all

At the end of the process, you should be already logged in CloudFoundry and be able to `cf push`.

In any case, you can login:

    $> [..] make scf-login

or source the envrc if you want to interact with your cluster manually (e.g. running `kubectl` commands):

    $> pushd build<clustername>
    $> .envrc
    $> kubectl get pods ...

which by default, is named `kind` so it will be: 

    $> pushd buildkind
    $> source .envrc

Your kubeconfig will be in `buildkind/kubeconfig`. You can also install `direnv`, and the `.envrc` will get loaded automatically when you enter the build dir, and unloaded when you exit.

To try out your SCF install, you can push a sample app by

    $> [..] make sample

Now that we have tried a local deployment, check out in the wiki how it can be used to drive deployments on remote backends as well (e.g. caasp)!