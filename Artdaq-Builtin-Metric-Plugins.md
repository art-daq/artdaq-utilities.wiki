# *artdaq* Builtin Metric Plugins

The following plugins are defined by the artdaq_utilities UPS product,
and are therefore always available to *artdaq* applications:

1.  file_metric: Logs metrics to a file

<!-- -->

1.  graphite_metric: Sends metrics to a Graphite server (Actually sends
    metrics in <name> <value> <timestamp> format to an arbitrary
    host:port using TCP)

<!-- -->

1.  msgFacility_metric: Logs metrics to the MessageFacility

For more information on using and configuring these plugins, see the
configuration files in $ARTDAQ_UTILITIES_DIR/fcl after setting up the
artdaq_utilities product, or in artdaq_utilities/Plugins/fcl in the
source tree.
