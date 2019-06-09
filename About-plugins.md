# About plugins

Every Julia plugin is essentially a Java class implementing a particular interface. Specifically:

* `org.altervista.mbilotta.julia.NumberFactory` for classes that provide **number factories**.
* `org.altervista.mbilotta.julia.Formula` for classes that provide **formulas**.
* `org.altervista.mbilotta.julia.Representation` for classes that provide **representations**.

Every plugin class is permitted to implement only one of these interfaces.