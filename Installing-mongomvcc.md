# Installing MongoMVCC

Grab MongoMVCC from our [download page](https://github.com/igd-geo/mongomvcc/downloads) at GitHub and put it into your classpath. The library depends on the MongoDB Java driver which you should also [download](https://github.com/mongodb/mongo-java-driver/downloads) and add to your classpath. After that you're ready to go! The library has no other prerequisites.

## OSGi

The jar library which you can get at our [download page](https://github.com/igd-geo/mongomvcc/downloads) already is an OSGi bundle. So is the [MongoDB Java driver](https://github.com/mongodb/mongo-java-driver/downloads). Simple put both libraries into your target platform.

## Using a build tool

### Maven

Add the following to your project's `pom.xml`:

```xml
<dependency>
  <groupId>de.fhg.igd</groupId>
  <artifactId>mongomvcc</artifactId>
  <version>0.5.0</version>
</dependency>
```

### Gradle/Grails

Add the following to your build file:

```groovy
compile 'de.fhg.igd:mongomvcc:0.5.0'
```

### Buildr

Add the following to your project's `buildfile`:

```ruby
compile.with 'de.fhg.igd:mongomvcc:jar:0.5.0'
```

### Sbt

Add the following to your `build.sbt`:

```scala
libraryDependencies += "de.fhg.igd" % "mongomvcc" % "0.5.0"
```

### Ivy

Add the following to your build file:

```xml
<dependency org="de.fhg.igd" name="mongomvcc" rev="0.5.0" >
  <artifact name="mongomvcc" type="jar" />
</dependency>
```