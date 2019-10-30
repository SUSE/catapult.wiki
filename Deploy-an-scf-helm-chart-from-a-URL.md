By default, the latest available (publicly) SCF chart is picked up automatically for you.

You can use `SCF_CHART` to specify a chart URL, or a local archive (zip and tgz are supported).

Examples:
 
    $> SCF_CHART="https://s3.amazonaws.com/xxx.zip" make all

or

    $> SCF_CHART="https://s3.amazonaws.com/xxx.tgz" make all

or

    $> SCF_CHART="/tmp/mychart.tgz" make all

or

    $> SCF_CHART="/tmp/mychart.zip" make all

## Setting up the chart and going step by step
  
Sometimes it is useful to go through the transitions ony by one.

First, call specifically the target that sets up the chart:

    $> SCF_CHART="https://s3.amazonaws.com/xxx.tgz" make scf-chart

You should have now `buildir/helm/*` and `buildir/kube/*`.

Now, create the scf-config-values.yaml:

    $> make scf-gen-config

And then install scf:

    $> make private modules/scf install