# Deploying an helm chart from URL

By default, the latest available (publicly) SCF chart is picked up automatically for you.

You can use `CHART_URL` to specify a chart URL, or a local archive (zip and tgz are supported).

## Examples
 
    $> CHART_URL="https://s3.amazonaws.com/xxx.zip" make all
    ...
    $> CHART_URL="https://s3.amazonaws.com/xxx.tgz" make scf-chart
    ...
    $> CHART_URL="/tmp/mychart.tgz" make scf-chart
    ...
    $> CHART_URL="/tmp/mychart.zip" make scf-chart