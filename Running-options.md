
The make targets can be executed separated, the only dependency is that some of them might require the cluster up.

 **Note on using other k8s deployments**

_Apart from kind, one can deploy kubernetes on a different flavour/infrastructure. `catapult` has support for few of them, and once a k8s connection is provided, the previous steps for deploying scf, stratos, tests can be reused. Eg:_

    $> BACKEND=caasp4os CLUSTER_NAME=yourcaasp4os make all tests-smoke


### Create a k8s cluster with kind

    $> make kind

The kubeconfig will be available under ```buildkind/kubeconfig```.

### Start a cluster

    $> make start

### Stop a running cluster

    $> make stop

### Cleaning up

    $> make clean

Or if the cluster was started but the build dir was lost:

    $> make force-clean

To recover a kubeconfig from a previous deployment:

    $> make recover

### Upgrading a deployment

You might want to tweak the values file after a deployment, to experiment e.g. different env variables or upgrade from another chart.

To accomplish that, after you have a deployment running, edit the file ```build/scf-config-values.yaml``` and run ```make scf-upgrade``` with the same options.

### Overriding a default stack

You can specify a default stack with ```DEFAULT_STACK```. e.g. to set a different default with an already existing deployment. You can just do:

    $> DEFAULT_STACK=cflinuxfs3 make scf-gen-config scf-upgrade

### Login in

Once the deployment of [SCF](https://github.com/SUSE/scf) succeeded, you can also manually login to your cluster if needed:

    $> make scf-login

### Upgrading from a new chart

You can also test upgrades, by just providing a new chart, regenerating the configs and triggering an helm upgrade:

    $> CHART_URL="xxx" DEFAULT_STACK=cflinuxfs3 make scf-chart scf-gen-config scf-upgrade

### Cluster terminal

If you want to open up a terminal inside a pod running in the cluster, you can do:

    $> [..] CLUSTER_NAME=test make module-extra-terminal