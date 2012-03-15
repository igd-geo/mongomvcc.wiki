The MongoMVCC build process is based on buildr. Please follow the [instructions on the buildr website](http://buildr.apache.org/installing.html) on how to install this tool.

Execute the following command to compile the library and to run the unit tests:

```bash
$ buildr compile test
```

If everything runs successfully, you may create a .jar library:

```bash
$ buildr clean package
```

The library will be located under the `target` directory. It is also a ready-to-use OSGi bundle.

## Eclipse

buildr includes a task that creates the files required to develop MongoMVCC in Eclipse. Run the following command:

```bash
$ buildr eclipse
```

Then import the project into your workspace. If Eclipse complains about your classpath, make sure the variable `M2_REPO` is set to your local Maven repository. You can change that variable under `Window/Preferences/Java/Build Path/Classpath Variables`.