## Where do they go?
Plugins live in the sos.plugins package. This is the first place that a proper python package exists on the python path (e.g. ./sos/plugins)

## The bare minimum
Essentially you need to create a class that inherits from one of the provided superclasses. Currently there is only one, RedHatPlugin.

```python
from sos.plugins import RedHatPlugin

class MyPlugin(RedHatPlugin):
    pass
```

## Let's copy some stuff
In order for a plugin to actually do any work one of the hook methods must be defined. The `setup` hook is called during normal collection on every enabled plugin.

```python
from sos.plugins import RedHatPlugin

class CopyTest(RedHatPlugin):
    """This plugin copies some stuff"""

    def setup(self):
        self.addCopySpecs([
            "/path/to/something/interesting",
            "/path/to/something/else/interesting",
            ])
```

The above will copy the two files specified in the `addCopySpecs` method to the final archive.

## I want to run a program too

If you wish to collect the output of a program as part of your collection process then you only need to call the `collectExtOutput` method.

```python
from sos.plugins import RedHatPlugin

class CopyTest(RedHatPlugin):
    """This plugin copies some stuff"""

    def setup(self):
        self.collectExtOutput("/path/to/bin -v")
        self.collectExtOutput('/path/to/bin | /path/to/another/bin | grep -v "stuff I want to omit")
```

## Dependencies

You can inform sosreport that your plugin should not be run unless certain conditions are met. In order to do this define a `checkenabled` method.

```python
from sos.plugins import RedHatPlugin
from os.path import exists

class DepTest(RedHatPlugin):
    """This plugin depends on something"""

    def checkenabled(self):
        return exists("/path/to/file/that/we/need")

    def setup(self):
        self.addCopySpecs([
            "/path/to/something",
            "/path/to/something/else",
        ])
```