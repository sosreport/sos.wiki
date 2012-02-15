The `AS7Mixin` superclass provides utility functions for plugins that target the JBOSS Application Server version 7. The following is an overview of all the methods provided by the mixin class:

`class Request(resource, operation='read-resource', parameters=None)`

This class encapsulates a request to make to the management API. 
`resource` is the full path to the resource.
`parameters` should be a dictionary.
k
`get_jboss_home()`

Returns the value of JBOSS_HOME as determined by sos option `home`, or global option `as7_home`. If neither is provided the environment variable `$JBOSS_HOME` is checked. Returns `None` if nothing is found.

`query(request_obj)`

Makes a request to the management API of a running AS7 instance. 