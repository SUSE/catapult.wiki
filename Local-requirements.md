## How to run

If you run the project locally, you need to be sure to have those software installed locally:

**Requirements:**

* Kubectl
* cf-cli (for logging and running smoke tests)
* Docker (for the kind backend, the default backend)
* Go (only to run smoke and cats tests)
* wget
* jq
* yq (for config.json et al)
* On MACOSX, you will need GNU versions of coreutils, awk (as gawk), sed, etc

### Get deps:

#### Kubectl

    $> curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
    && chmod +x ./kubectl && mv ./kubectl /usr/local/bin/kubectl

#### cf-cli

    $> curl -L "https://packages.cloudfoundry.org/stable?release=linux64-binary&source=github" | tar -zx
    $> mv cf /usr/local/bin
    $> chmod +x /usr/local/bin/cf

