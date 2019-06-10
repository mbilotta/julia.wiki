Every Julia plugin is essentially a Java class implementing a particular interface. Specifically:

* `org.altervista.mbilotta.julia.NumberFactory` for classes that are **number factories**.
* `org.altervista.mbilotta.julia.Formula` for classes that are **formulas**.
* `org.altervista.mbilotta.julia.Representation` for classes that are **representations**.

These interfaces cannot be mixed. You can't have a class that is, say, both a formula and a representation.

Beside methods declared by the plugin interface, plugin classes may expose **properties** like JavaBeans do. Properties are used to provide computation parameters (inputs) to the end-user. So properties of a plugin class must be:

* **public**
* **writeable** (they must have a setter method).

Of course the second requirement does not apply to properties declared by the plugin interface. Those properties are not subject to any of the constraints discussed in this page. Unless otherwise stated, when talking about
_properties of a plugin class_, we will always refer to properties not declared by the plugin interface.

Properties of a plugin class may also be readable and the eventual getter methods will be called right after construction to check for the presence of default values. A returned null indicates the absence of such default for a particular property.

## Currently supported property types

* `int`
* `double`
* `org.altervista.mbilotta.julia.Decimal`
* `org.altervista.mbilotta.julia.math.Real`
* `boolean`
* any `enum` type
* `org.altervista.mbilotta.julia.Gradient`
* `java.awt.Color`
* any other type provided some static methods needed by Julia are declared in the plugin class.

TODO

## Plugin descriptors

TODO