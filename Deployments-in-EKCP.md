bkindwscf supports [ekcp](https://github.com/mudler/ekcp) out of the box. If you are looking for how to deploy EKCP have a look at [Deployment setups](https://github.com/mudler/ekcp/wiki/Deployment-setups).

Once you have an EKCP host, the only thing needed to consume the API is to configure the `EKCP_HOST` environment variable to point to your master ip (e.g. `EKCP_HOST=<master_ip>:<master_port>`). All the `kind` make target will now point to the remote clusters allocated by EKCP.

bkindwscf will use as a context for your cluster `CLUSTER_NAME`, and will translate all destroy/create cluster commands to api calls.

## Examples

Destroying a remote cluster named "test"

    $> [..] CLUSTER_NAME=test EKCP_HOST=127.0.0.1:8030 make clean


Creating a remote cluster named "test" (and removing the old one)

    $> [..] CLUSTER_NAME=test EKCP_HOST=127.0.0.1:8030 make kind