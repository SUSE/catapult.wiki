## How to run

If you run the project locally, you need to be sure to have those software installed locally:

**Requirements:**


* Helm (>2.12, https://github.com/helm/helm/issues/5054)
* Kubectl
* cf-cli (for logging and running smoke tests)
* Docker running on the host
* Go (only to run smoke and cats tests)
* wget
* jq
* yq (for config.json et al)
* On MACOSX, you will need GNU versions of coreutils, awk (as gawk), sed, etc

### Get deps:

#### Helm

    $> curl -L https://git.io/get_helm.sh | sudo bash

#### Kubectl

    $> curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
    && chmod +x ./kubectl && mv ./kubectl /usr/local/bin/kubectl

#### cf-cli

    $> curl -L "https://packages.cloudfoundry.org/stable?release=linux64-binary&source=github" | tar -zx
    $> mv cf /usr/local/bin
    $> chmod +x /usr/local/bin/cf

