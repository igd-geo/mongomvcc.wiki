The MongoMVCC build process is based on [Gradle](http://www.gradle.org/). You don't have to install anything but a recent JDK. Execute the following command from the source tree to compile MongoMVCC and create the library:

```bash
$ ./gradlew jar
```

The library will be located under the `build/libs` directory. It is also a ready-to-use OSGi bundle.

For more information about Gradle and the tasks you may execute, visit the [online documentation](http://www.gradle.org/documentation).

## Running unit tests

You can run all unit tests using the following command:

```bash
$ ./gradlew test
```

**ATTENTION:** The unit tests need a running MongoDB instance on the same machine. A new database called `mvcctest` will be created and dropped later. **If there already is such a database it will be completely overwritten. Please be absolutely sure about what you are doing before running the unit tests.**

## Eclipse

Gradle includes a task that creates the files required to develop MongoMVCC in Eclipse. Run the following command:

```bash
$ ./gradlew eclipse
```

Then import the project into your workspace.

Happy coding!