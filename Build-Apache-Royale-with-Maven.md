Apache Royale can be built with maven. Royale consists of three parts: The _compiler_, _typedefs_ and the _framework(asjs)_, each is hosted in a separate GIT repository and have to be built and released separately. The order hereby is:

1. [Compiler](https://github.com/apache/royale-compiler)
2. [Typedefs](https://github.com/apache/royale-typedefs)
3. [Framework](https://github.com/apache/royale-asjs)

In addition to building the framework libraries, the framework module also assembles the binary distribution of the Royale SDK.

It also has a feature of **assembling a fully functional Royale distribution** in a directory of choice, by setting an additional environment variable: _distributionTargetFolder_. If you set this to the path of a directory, the build will create a distribution there. This can then be used directly in your IDE of choice.

## Steps

1. Install Java from: http://www.oracle.com/technetwork/java/javase/downloads/index.html
2. Install Maven 3.3.1 or greater from: http://maven.apache.org/download.cgi (I'm using 3.5.0)
    1. Download the archive
    2. Unpack the archive
    3. Set your systems PATH to the bin directory (I usually define a MAVEN_HOME to the unpacked directory and then add $MAVEN_HOME/bin to the PATH)
3. Download the "Flash Player projector content debugger" for your system from: https://www.adobe.com/support/flashplayer/debug_downloads.html (The Browser plugin or ActiveX component will not work)
    1. Set an environment variable called FLASHPLAYER_DEBUGGER and set it to the path of the Flash Debug Player executable (On windows and Linux machined this is trivial as you simply provide the full path (including the executable name), on Mac's this will look something like this: {Place the Player is installed to}/Flash Player.app/Contents/MacOS/Flash Player Debugger)

    Example for Windows:
    ```
    FLASHPLAYER_DEBUGGER=C:\Program Files\Adobe\Flash\flashplayer_22_sa_debug.exe
    ```

    Example for Linux:
    ```
    FLASHPLAYER_DEBUGGER=/opt/adobe/flash/flashplayer_11_sa_debug.i386/flashplayerdebugger
    ```

    Example for Mac:
    ```
    FLASHPLAYER_DEBUGGER=/Applications/Adobe/Flash/22.0/Flash Player.app/Contents/MacOS/Flash Player Debugger
    ```

4. Build Compiler (royale-compiler)

    1. Clone:
    ```
    git clone https://github.com/apache/royale-compiler.git royale-compiler
    ```

    2. Go into the new directory:
    ```
    cd royale-compiler
    git checkout develop
    ```

    3. Build the compiler:
    ```
    mvn -s settings-template.xml clean install
    ```

    This will execute all unit-tests and integration-tests. You can however run the build without any tests:
    ```
    mvn -s settings-template.xml -DskipTests clean install
    ```

    And if you just want to run the unit-tests and skip the integration-tests:
    ```
    mvn -s settings-template.xml -DskipITs clean install
    ```

5. Build Typedefs (royale-typedefs)

    1. Clone:
    ```
    git clone https://github.com/apache/royale-typedefs.git royale-typedefs
    ```

    2. Go into the new directory:
    ```
    cd royale-typedefs
    git checkout develop
    ```

    3. Build the typedefs:
    ```
    mvn -s settings-template.xml clean install
    ```

6. Build the Framework (royale-asjs)

    1. Clone:
    ```
    git clone https://github.com/apache/royale-asjs.git royale-asjs
    ```

    2. Go into the new directory:
    ```
    cd royale-asjs
    git checkout develop
    ```

    3. Build the framework libs:
    ```
    mvn -s settings-template.xml clean install -Pgenerate-swcs-for-swf
    ```

   Now you have compiler, typedefs and framework ready. If you want to make some modification you can make the change and build only the part that was modified and you'll be ready to use it in your own project.

### Following builds

   Notice that after the first build, you can run a more simple instruction for compiler, typedefs and framework for subsequent builds. You just need to position on each repo and execute the following simple line:

    mvn clean install

   Optional: if something change in helper jars (compiler-build-tools and compiler-jburg-types), you'll need to build the compiler utilities. This happens rarely:

    mvn -s settings-template.xml clean install -P utils

Optionaly you can run without test for convenience (-DskipTests)

### Build All SWCs

To build all SWCs for Maven, you need to use the profiles that create the SWF SWCs. We changed the default to not require the Adobe artifacts. The command line is :

    mvn clean install -P generate-swcs-for-swf,main

Similarly, when building examples, to get the SWF output you have to specify

    mvn clean install -P generate-swf

### Build distribution (Royale SDK) with Maven

Note: distribution is not completely working and needs to be fixed. In the meanwhile you can use ANT to create a SDK from scratch from royale-asjs root folder using `mvn clean install -Pgenerate-swcs-for-swf`. Use `ant super-clean` to ensure the folder doesn't contain any stale files that could make the process fail.

   Optionally you can also build the distribution binaries:

   ```
   mvn -s settings-template.xml -P build-distribution clean install
   ```

   Optionally you can also build the distribution binaries and a local distribution (including dependencies for Flash, AIR) in a local directory:
   ```
   mvn -s settings-template.xml -DdistributionTargetFolder={pathToDistributionDirectory} -P build-distribution clean install
   ```

>The reason for specifying the "-s settings-template.xml" is that we currently are using unreleased artifacts for the mavenizer. If we don't explicitly tell maven to also look in the Apache Snapshot Repo, it will not find these. This option will no longer be needed as soon as we have released the Mavenizer for a first time.