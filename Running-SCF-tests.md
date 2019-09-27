
## Running Tests

You can also run smoke and cats tests against an already running cluster with SCF deployed (specify with `CLUSTER_NAME`):

## Running in a Kube pod

### SCF smokes

    $> [..] CLUSTER_NAME=scf make smoke-scf

### Cats

    $> [..] CLUSTER_NAME=scf make kubecats

### Smokes

    $> [..] CLUSTER_NAME=scf make smoke-kube

### BRATs

    $> [..] BRATS_BUILDPACK=nodejs BRATS_BUILDPACK_URL=https://...zip BRATS_BUILDPACK_VERSION=1.11 CLUSTER_NAME=scf make brats

## Locally

### Smoke

    $> [..] CLUSTER_NAME=test make smoke

### CATs

    $> [..] CLUSTER_NAME=test make cats


If what you really want is just running tests, you can also chain the make target ( *e.g.* ```make all smoke cats```).

**Note**: You need go installed to run smoke and cats tests