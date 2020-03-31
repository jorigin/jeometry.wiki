# Integrating Jeometry within your Maven project

***

Using Jeometry within your Maven project can be done by adding the followind dependencies to your POM file within the `<dependencies>` section:

```xml
<!-- The Jeometry API that contains all interfaces -->
<dependency>
  <groupId>org.jorigin</groupId>
  <artifactId>jeometry-api</artifactId>
  <version>1.0.0</version>
</dependency>

<!-- The Jeometry Simple implementation -->
<dependency>
  <groupId>org.jorigin</groupId>
  <artifactId>jeometry-simple</artifactId>
  <version>1.0.0</version>
</dependency>
```
The `<dependencies>` value has to be set to the version you need.

If you want to load a specific implementation (like MTJ, OjAlgo, EJML, ...), you can add the specific dependency to your POM file, for example:

```xml
<!-- The Jeometry MTJ implementation -->
<dependency>
  <groupId>org.jorigin</groupId>
  <artifactId>jeometry-mtj</artifactId>
  <version>1.0.0</version>
</dependency>
```

# Using Jeometry and specific implementations
If you are using Jeometry and its standard implementation (jeometry-simple), there is no specific need in order to use the provided interfaces. You can have a look to [Get started](XXX) in order to see how to use the interfaces.

If you are using a specific implementation of Jeometry (MTJ, OjAlgo, EJML, ...), you have to specify explicitely the implementation to use. For that there is 2 ways:

## Setting the Jeometry implementation as a Java property
