As per the old CAP1 documentation for setting up a mirror registry, I modified the mirroring script to mirror all kubecf/CAP images from imagelist.txt from both cf-operator and kubecf to the mirror registry, using both `cap` org as well as any non-`cap` org for images which reference other orgs (`cfcontainerization` for example). This made it easier to ensure images were pulled regardless of which org the release tried to pull them from after overrides which mainly referenced the `cap` org.

Additionally, I modified catapult to include experimental airgap features when using a CaaSP backend:
- `kubecf-clean` steps will now remove airgap settings if the backend is CaaSP
- `module-experimental-airgap-up` target applies airgap settings, consisting of a cilium network policy and IPtables rules (more details below)
- `kubecf-install` and `kubecf-gen-config` customize behaviour based on whether the `DOCKER_REGISTRY` variable is set. This *must* be set to your mirror registry's address in order to successfully deploy kubecf in airgapped mode

Note that these changes go under kubecf module and not the caasp4os backend, because the CiliumNetworkPolicies must be created in the scf and cf-operator namespaces

Usage notes: An airgapped mode can be applied to an already existing cluster (untested) or to CaaSP when kubecf has not yet been installed. In this case, the scf and cf-operator namespaces will be created. In order to run the full lifecycle with airgapped settings, you *must* use the `kubecf-install` target to install kubecf, as `make kubecf` has `kubecf-clean` as a dependency, which will tear down airgap settings. In other words, if you have a clean CaaSP cluster, these are prerequisites and steps needed to install kubecf in airgapped mode:

### prerequisites
- A mirror registry should be running within the same network as your CaaSP cluster, and all images required for the intended kubecf version should be pushed to it (see mirror script below)
- Your CaaSP4 nodes should have the `CRIO_OPTIONS=...` string in `/etc/sysconfig/crio` modified to include `--insecure-registry=$DOCKER_REGISTRY` for each node, and crio should be restarted after this change. This allows your CaaSP nodes to pull insecure images from your mirror registry
- `DOCKER_REGISTRY` must be set before attempting to install kubecf

### airgapped installation steps
- `make module-experimental-airgap-up`
- `make kubecf-chart`
- `make kubecf-gen-config`
- `make kubecf-install`

`kubecf-clean`'s dependency on `module-experimental-airgap-down` was a decision made to ensure users don't accidentally leave a CaaSP cluster in an airgapped or partially airgapped state, as doing so can result in hard-to-debug errors

Technical details:
Initially the attempt to add an airgap mode consisted of adding iptables rules which prevented the CaaSP nodes from directing network traffic outside of the local network. This worked fine for system-level CaaSP services and ensured images were being pulled from the mirror registry; however, it became apparent that containers were still able to talk to the greater internet. The CiliumNetworkPolicy now created as part of the airgap settings [here](https://github.com/SUSE/catapult/blob/dd3568dd977467937bc48b2d86a1c1651dc63051/modules/experimental/cilium-block-egress.yaml) restricts wider internet communication while allowing inter-pod and intranet communication.

An example of how to mirror the images to a custom `DOCKER_REGISTRY` (using the same `DOCKER_REGISTRY` variable that needs to be set when deploying kubecf) can be found below, and will need to be run for both cf-operator and kubecf `imagelist.txt`s.

```
for image in $(cat $IMAGELIST); do
  if [[ $( echo $image | grep -o '/' | tr -d '\r\n' | wc -c) -eq 1 ]]; then
    image=docker.io/$image
  fi
  reg=$(cut -d/ -f1 <<< $image)
  org=$(cut -d/ -f2 <<< $image)
  repo=$(cut -d/ -f3 <<< $image)
  docker pull $image
  docker tag $image $DOCKER_REGISTRY/$org/$repo
  # push to additional 'orgs' in case some are hardcoded in charts. Doesn't duplicate files on disk, just adds additional tags
  docker tag $image $DOCKER_REGISTRY/cap/$repo
  docker tag $image $DOCKER_REGISTRY/cfcontainerization/$repo
  docker push $DOCKER_REGISTRY/cap/$repo
  docker push $DOCKER_REGISTRY/cap/$repo
  docker push $DOCKER_REGISTRY/cfcontainerization/$repo
done
```
