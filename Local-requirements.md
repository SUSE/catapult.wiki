## How to run

If you run the project locally, you need to be sure to have those software installed locally:

**Requirements:**

* Kubectl
* cf-cli (for logging and running smoke tests)
* Docker (for the kind backend, which is the default)
* Go (only to run smoke and cats tests)
* wget
* jq
* yq (for config.json et al)
* Helm (if from system, needs to be >2.12, https://github.com/helm/helm/issues/5054 - otherwise a pinned version will be downloaded automatically if not present)
* On MACOSX, you will need GNU versions of coreutils, awk (as gawk), sed, etc

For the non-default backends you may need different bits and pieces. Eg: caasp4os needs access to an openstack deployment, and docker locally. EKCP needs an EKCP host. Minikube needs a KVM domain, etc. See their respective docs.

### Get deps:

#### Kubectl

    $> curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
    && chmod +x ./kubectl && mv ./kubectl /usr/local/bin/kubectl

#### cf-cli

    $> curl -L "https://packages.cloudfoundry.org/stable?release=linux64-binary&source=github" | tar -zx
    $> mv cf /usr/local/bin
    $> chmod +x /usr/local/bin/cf

