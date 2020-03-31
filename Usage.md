# Integrating Jeometry within your Maven project

***

Using Jeometry within your MAven project can be done by adding the followind dependencies to your POM file within the `<dependencies>` section:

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
<!-- The Jeometry MTJimplementation -->
<dependency>
  <groupId>org.jorigin</groupId>
  <artifactId>jeometry-mtj</artifactId>
  <version>1.0.0</version>
</dependency>
```

