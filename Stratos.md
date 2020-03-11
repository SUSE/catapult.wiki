
### Installing the Stratos console

You can run the ```stratos``` target separately after deployment or either append it to other targets:

    $> [..] make [...] stratos

### Removing the Stratos console

As expected, one can do:

    $> [..] make [...] stratos-clean

### Upgrading the Stratos console


    $> [..] STRATOS_CHART=<url_or_path> make scf-chart scf-gen-config stratos-upgrade


# Stratos metrics

The same is true for stratos metrics:

    $> [..] make [...] METRICS_CHART=<url_or_path> metrics
    $> [..] make [...] metrics-clean
