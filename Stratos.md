
### Installing the Stratos console

You can run the ```stratos``` target separately after deployment or either append it to other targets:

    $> [..] make [...] stratos

### Removing the Stratos console

As expected, one can do:

    $> [..] make [...] stratos-clean

### Upgrading the Stratos console


    $> [..] STRATOS_CHART=<url or abs path to .zip or .tgz chart> make [...] scf-chart scf-gen-config stratos-upgrade