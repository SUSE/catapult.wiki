By default, the latest available (publicly) SCF chart is picked up automatically for you.

You can use `SCF_CHART` to specify a chart URL, or a local archive (zip and tgz are supported).

## Examples
 
    $> SCF_CHART="https://s3.amazonaws.com/xxx.zip" make all
    
or

    $> SCF_CHART="https://s3.amazonaws.com/xxx.tgz" make scf-chart

or

    $> SCF_CHART="/tmp/mychart.tgz" make scf-chart

or

    $> SCF_CHART="/tmp/mychart.zip" make scf-chart