A policy is a bit of code that Sosreport delegates to to make decisions about how to behave on a particular distribution. Each supported distribution requires a policy class. Policies are responsible for providing validation on whether or not a plugin can run on the system they understand as well as provide a simple API into the package manager (if applicable) among other distribution-level details.

## What's required?

Sosreport loads policies dynamically in the same way that it loads plugins. All policies live in `$SOSROOT/policies/` and are plain python source files. The name of the python source file does not matter, but it makes the most sense to name them after the distribution that they support. Inside the file there must be at least one class that subclasses the `Policy` superclass and implements a few methods.

The class below represents the minimum set of things that a policy is required to do to be useful to Sosreport.

```python
import os
from sos.policies import Policy
from sos.plugins import MyPluginSuperClass

class MyPolicy(Policy):

    distro = "My Distribution"
    valid_subclasses = [MyPluginSuperClass]

    @classmethod
    def check(class_):
        return os.path.isfile('/path/to/my/distribution/identity')
```

The `distro` class variable is used as a substitution for the preamble message before Sosreport collection runs. It will be used to help notify the user what distribution that Sosreport thinks that it is operating on before a collection ensues (as long as the user isn't running in `-batch` mode).

The `check()` method is called once per Policy subclass and is responsible for letting Sosreport know if it thinks that the underlying platform is the distribution it understands. The check made by this method should be designed to be mutually exclusive with every other Policy subclass as the first check that returns True wins.

## Extras

There are many more methods that can be implemented by your Policy subclass. Many of these methods have usable defaults in the Superclass. 

```python
def is_root(self)
```

This method is responsible for determining if the process owner is a superuser. The default checks the user's uid (on unix). This method must be override for systems where os.getuid is not sufficient.

```python
def get_preferred_archive(self)
```

This method is responsible for returning a subclass of the type Archive. There are two provided in `sos.utilities`, `TarFileArchive` and `ZipFileArchive`. The default is `TarFileArchive`. An abstract `FileCacheArchive` provides a facility for building a temporary archive at a policy defined location in the file system. Subclasses should override the `finalize()` method to create a final archive file from the temporary tree. This class is used by the current `TarFileArchive` implementation. 


```python
def validate_plugin(self, plugin_class)
```

The `validate_plugin()` method is called once for each plugin that is dynamically loaded by Sosreport to determine it's fitness to run on the determined distribution. This is usually done by checking the Superclass of the plugin. It is expected for plugins to tell Sosreport which distribution(s) that they support by Tagging themselves with the proper superclasses. You should only override this method if you need to do something more complex than checking the plugin's class hierarchy.

## Linux Policies

Be aware that if you wish to add a policy for a Linux-based operating system that you may want to start with the `LinuxPolicy` superclass. This policy contains many helpful implementations that should save you a lot of work.

## Package Managers
***NOTE: See [Issue #80](//github.com/user/project/issues/80) for discussion of the PackageManager API. Package NVR data is currently not supported.***
 
Generally, any platform with a package manager can be supported simply by using the `PackageManager` superclass and providing a string that defines how to get a full listing of packages on the system in the following format:

`package name|major.minor.bugfix version\n`

Here is an example from the RedHatPolicy:

```python
self.package_manager = PackageManager('rpm -qa --queryformat "%{NAME}|%{VERSION}\\n"')
```

If the above doesn't work for you then you will need to implement a `PackageManager` class that plugins can interact with. Generally all you must do is define how to get the full list of packages:

```python
from sos.policies import PackageManager

class MyPackageManager(PackageManager):

    def allPkgs(self):
        return {
            'package_name': {
                'name': 'package_name',
                'version': ('1', '0', '0'), # version 1.0.0
                # so on and so on...
            }
        }
```

The default PackageManager class should work if you lack a real package manager on the system.

```python

class PackageManager(object):

    def allPkgsByName(self, name):
        """
        Return a list of packages that match name.
        """
        return fnmatch.filter(self.allPkgs().keys(), name)

    def allPkgsByNameRegex(self, regex_name, flags=None):
        """
        Return a list of packages that match regex_name.
        """
        reg = re.compile(regex_name, flags)
        return [pkg for pkg in self.allPkgs().keys() if reg.match(pkg)]

    def pkgByName(self, name):
        """
        Return a single package that matches name.
        """
        try:
            self.AllPkgsByName(name)[-1]
        except Exception:
            return None

    def allPkgs(self):
        """
        Return a list of all packages.
        """
        return []

    def pkgNVRA(self, pkg):
        fields = pkg.split("-")
        version, release, arch = fields[-3:]
        name = "-".join(fields[:-3])
        return (name, version, release, arch)
```