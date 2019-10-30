
## Running Tests

You can also run smoke and cats tests against an already running cluster with SCF deployed (specify with `CLUSTER_NAME`):

## Running in a Kube pod

### SCF smokes

    $> [..] make tests-smoke-scf

### Cats

    $> [..] make tests-kubecats

### Smokes

    $> [..] make tests-smoke-kube

### BRATs

    $> [..] BRATS_BUILDPACK=nodejs \
            BRATS_BUILDPACK_URL=https://...zip \
            BRATS_BUILDPACK_VERSION=1.11 \
            make tests-brats

## Locally

### Smoke

    $> [..] make tests-smoke

### CATs

    $> [..] make tests-cats


If what you really want is just running tests, you can also chain the make target ( *e.g.* ```make all tests-smoke tests-cats```).

**Note**: You need go installed to run smoke and cats tests