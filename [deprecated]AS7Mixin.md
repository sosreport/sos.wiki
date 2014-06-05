***The AS7Mixin was deprecated and removed prior to the release of sos-3.0***

The `AS7Mixin` superclass provides utility functions for plugins that target the JBOSS Application Server version 7. The following is an overview of all the methods provided by the mixin class:

### class Request(resource, operation='read-resource', parameters=None)

This class encapsulates a request to make to the management API. 
`resource` is the full path to the resource.
`parameters` should be a dictionary.

### query(request_obj)

Makes a request to the management API of a running AS7 instance.
`request_obj` is an instance of Request

### set_domain_info(parameters=None)

Adds domain information to the parameters object to be used with query, if the information is provided.

### resource_to_file(resource=None, parameters=None, operation='read-resource', outfile=None)

This function is a wrapper around query that will store the output of `query` to a file in the report archive.

### get_jboss_home()

Returns the value of JBOSS_HOME as determined by sos option `home`, or global option `as7_home`. If neither is provided the environment variable `$JBOSS_HOME` is checked. Returns `None` if nothing is found.

