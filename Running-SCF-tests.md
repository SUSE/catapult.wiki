
## Running Tests

You can also run smoke and cats tests against an already running cluster with SCF deployed (specify with `CLUSTER_NAME`):

## Running in a Kube pod

### SCF smokes

    $> [..] CLUSTER_NAME=scf make tests-smoke-scf

### Cats

    $> [..] CLUSTER_NAME=scf make tests-kubecats

### Smokes

    $> [..] CLUSTER_NAME=scf make tests-smoke-kube

### BRATs

    $> [..] BRATS_BUILDPACK=nodejs BRATS_BUILDPACK_URL=https://...zip BRATS_BUILDPACK_VERSION=1.11 CLUSTER_NAME=scf make tests-brats

## Locally

### Smoke

    $> [..] CLUSTER_NAME=test make tests-smoke

### CATs

    $> [..] CLUSTER_NAME=test make tests-cats


If what you really want is just running tests, you can also chain the make target ( *e.g.* ```make all tests-smoke tests-cats```).

**Note**: You need go installed to run smoke and cats tests