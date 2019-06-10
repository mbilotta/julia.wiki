Every Julia plugin is essentially a Java class implementing a particular interface. Specifically:

* `org.altervista.mbilotta.julia.NumberFactory` for classes that are **number factories**.
* `org.altervista.mbilotta.julia.Formula` for classes that are **formulas**.
* `org.altervista.mbilotta.julia.Representation` for classes that are **representations**.

These interfaces cannot be mixed. You can't have a class that is, say, both a formula and a representation.

Beside methods required by its inteface, plugin classes may expose **properties** like JavaBeans do. Properties are used to provide computation parameters to the end-user. So properties of plugin classes must be:

* **public**
* **writeable** (they must have a setter method).

Of course the second requirement does not apply to properties specified by the plugin interface.