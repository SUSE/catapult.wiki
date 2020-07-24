## Basic stress test and benchmark

Catapult can be used to run a small stress tool from https://github.com/mudler/cf-benchmark-tools which does use ([hey](https://github.com/rakyll/hey)) to create load on the cf endpoints. It also records reply times to detect unusual slowdowns.

### Running it after a fresh deployment

In order to execute the stress benchmark on an already deployed system, you first need be logged into the cluster and push an application that the stress test will run against. After that the benchmark will run against the pushed application To do all that you can run

`CLUSTER_NAME=your_cluster_name make kubecf-login sample tests-stress-benchmark`

### Running it against deployed apps
If you already are logged in and have an app deployed that you want the test to run against, you can just run

`CLUSTER_NAME=your_cluster_name make tests-stress-benchmark`

### Test parameters

It also is possible to change the test parameters, the defaults are

```
TEST_CONCURRENCY=2
TEST_RATE=-2
TEST_DURATION=20m
```

You can just pass your own values like e.g.

`TEST_DURATION=1m CLUSTER_NAME=chuller make tests-stress-benchmark`






