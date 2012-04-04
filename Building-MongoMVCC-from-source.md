The MongoMVCC build process is based on [Gradle](http://www.gradle.org/). Just [download the binary distribution](http://www.gradle.org/downloads) and extract it to any location. Add the `bin` subdirectory to your path and execute the following command to compile MongoMVCC and to run all unit tests:

```bash
$ gradle build
```

The library will be located under the `build/libs` directory. It is also a ready-to-use OSGi bundle.

For more information about Gradle and the tasks you may execute, visit the [online documentation](http://www.gradle.org/documentation).

## Eclipse

Gradle includes a task that creates the files required to develop MongoMVCC in Eclipse. Run the following command:

```bash
$ gradle eclipse
```

Then import the project into your workspace.

Happy coding!