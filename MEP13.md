.. contents:: Table of Contents

.. author:: Todd Jennings

.. date:: January 16 2013

Status
------

- **Discussion**

Branches and Pull requests
--------------------------

None

Abstract
--------

Wrap all of the matplotlib set_ and get_ methods with python properties, allowing them to be read and written like class attributes.

Detailed description
--------------------

Currently matplotlib uses set_ and get_ functions for reading and writing data related to classes.  However, since 2.6 python supports properties, which allow such setter and getter functions to be accessed as though they were attributes.  This proposal would implement all existing set_ and get_ methods as attributes.

Implementation
--------------

1. All existing getter and setter methods will need to have two aliases, one with the get_ or set_ prefix and one without.  Getter methods that currently lack prefixes should be recording in a text file.
2. Classes should be reorganized so setter and getter methods are sequential in the code, with getter methods first.
3. Property decorators will be added to the setter and getter methods without the prefix.  Those with the prefix will be marked as deprecated.
4. Docstrings will need to be rewritten so the getter with the prefix has the current docstring and the getter without the prefix has a generic docstring appropriate for an attribute.
5. Automatic alias generation will need to be modified so it will also create aliases for the properties.
6. All instances of getter and setter method calls will need to be changed to attribute access.
7. All setter and getter aliases with prefixes will be removed

The following steps can be done simultaneously: 1 and 2, 3 and 4, 5 and 6.

Only the following steps must be done in the same release: 3, 4, and 5.  All other changes can be done in separate releases.

Backward compatibility
----------------------

All existing getter methods that do not have a prefix (such as get_) will need to be changed from function calls to attribute access.  In most cases this will only require removing the parenthesis.

Alternatives
------------

Instead of using decorators, it is also possible to use the property function.  This would change the procedure so that all getter methods that lack a prefix will need to be renamed or removed.  This makes handling docstrings more difficult and harder to read.

It is not necessary to deprecate the setter and getter methods, but leaving them in will complicate the code.

This could also serve as an opportunity to rewrite or even remove automatic alias generation.
