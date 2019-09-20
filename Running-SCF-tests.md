
## Running Tests

You can also run smoke and cats tests against an already running cluster with SCF deployed (specify with `CLUSTER_NAME`):

### Smoke

    $> [..] CLUSTER_NAME=test make smoke

### CATs

    $> [..] CLUSTER_NAME=test make cats

### SCF smokes

(runs inside a kube pod)

    $> [..] CLUSTER_NAME=scf make smoke-scf

If what you really want is just running tests, you can also chain the make target ( *e.g.* ```make all smoke cats```).

**Note**: You need go installed to run smoke and cats tests