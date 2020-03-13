## How to run

If you run the project locally, you need to be sure to have those software installed locally:

**Requirements:**

* Docker (for the kind backend, which is the default)
* Go (only to run smoke and cats tests)
* wget
* jq
* yq (for config.json et al)
* yaml-patch
* direnv (optional but encouraged, for sourcing `buildfolder/.envrc` automatically)
  * Don't forget to add a `eval "$(direnv hook zsh)"` or the like to your shell environment
* On MACOSX, you will need GNU versions of coreutils, awk (as gawk), sed, etc

For the non-default backends you may need different bits and pieces. Eg: caasp4os needs access to an openstack deployment, and docker locally. EKCP needs an EKCP host. Minikube needs a KVM domain, etc. See their respective docs and the backend options in `backend/foo/defaults.sh`.

Helm, kubectl, and cf CLI get downloaded by default, pinned to the correct version needed by the backend.