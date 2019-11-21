Apache Royale can be built with [Maven](https://maven.apache.org).

Royale consists of three parts: The _compiler_, _typedefs_ and the _framework(asjs)_, each is hosted in a separate GIT repository and have to be built and released separately. The order hereby is:

1. [Compiler](https://github.com/apache/royale-compiler)
2. [Typedefs](https://github.com/apache/royale-typedefs)
3. [Framework](https://github.com/apache/royale-asjs)

In addition to building the framework libraries, the framework module also assembles the binary distribution of the Royale SDK to use in your IDE of choice.

## Requirements

1. Install Java from: http://www.oracle.com/technetwork/java/javase/downloads/index.html (minimum version 8)
2. Install Maven from: http://maven.apache.org/download.cgi (minimum version 3.3.1)
    1. Download the archive
    2. Unpack the archive
    3. Set your system PATH to the bin directory

> if you don't have Maven installed, you can use **mvnw** (or [Maven Wrapper](https://github.com/takari/maven-wrapper)) available in each root repository folder, that allows you check if maven exists in your system and install latest version if nothing is found.

3. Download the "Flash Player projector content debugger" for your system from: https://www.adobe.com/support/flashplayer/debug_downloads.html (The Browser plugin or ActiveX component will not work)
    1. Set an environment variable called FLASHPLAYER_DEBUGGER and set it to the path of the Flash Debug Player executable (On windows and Linux machined this is trivial as you simply provide the full path (including the executable name), on Mac's this will look something like this: {Place the Player is installed to}/Flash Player.app/Contents/MacOS/Flash Player Debugger)

    Example for Windows:
    ```sh
    FLASHPLAYER_DEBUGGER=C:\Program Files\Adobe\Flash\flashplayer_22_sa_debug.exe
    ```

    Example for Linux:
    ```sh
    FLASHPLAYER_DEBUGGER=/opt/adobe/flash/flashplayer_11_sa_debug.i386/flashplayerdebugger
    ```

    Example for Mac:
    ```sh
    FLASHPLAYER_DEBUGGER=/Applications/Adobe/Flash/22.0/Flash Player.app/Contents/MacOS/Flash Player Debugger
    ```

## Build Steps

1. First you need to build Compiler (royale-compiler)

    1. Clone:
    ```sh
    git clone https://github.com/apache/royale-compiler.git royale-compiler
    ```

    2. Go into the new directory:
    ```sh
    cd royale-compiler
    git checkout develop
    ```

    3. Build the compiler:
    ```sh
    mvn clean install
    ```

    > This will execute all unit-tests and integration-tests. You can however run the build without any tests adding `-DskipTests` or skip just the integration-tests with `-DskipITs`

2. Next, build Typedefs (royale-typedefs)

    1. Clone:
    ```sh
    git clone https://github.com/apache/royale-typedefs.git royale-typedefs
    ```

    2. Go into the new directory:
    ```sh
    cd royale-typedefs
    git checkout develop
    ```

    3. Build the typedefs:
    ```sh
    mvn clean install
    ```

3. Finally, build the Framework (royale-asjs)

    1. Clone:
    ```sh
    git clone https://github.com/apache/royale-asjs.git royale-asjs
    ```

    2. Go into the new directory:
    ```sh
    cd royale-asjs
    git checkout develop
    ```

    3. Build the framework libs:
    ```sh
    mvn clean install
    ```

Now you have compiler, typedefs and framework ready. That's all :).

> If you want to make some modification you can make the change and build only the part that was modified and you'll be ready to use it in your own project. To do so just go to the sub project folder and run `mvn clean install`.

### Optional Maven Profiles for Framework (royale-asjs)

If you build without any profile, only framework is built, but no examples or distribution. To build optional parts, the following profiles can be added to the command line using `-P` maven option:

* **with-ui-testsuite**: It also builds the testsuite modules and runs the integration-tests
> You can use [the latest geckodriver](https://github.com/mozilla/geckodriver/releases) to run the _Selenium UI tests in Firefox_ adding `-Dwebdriver.gecko.driver=/Users/christofer.dutz/Downloads/geckodriver`
* **option-with-swf**: It also makes each module build the SWF version.
* **with-examples**: It builds the all examples in `examples` folder too.
* **with-distribution**: It lets the build also build the _distribution_ (the Apache Royale SDK to use with an IDE). To build in the folder of your choice use `-DdistributionTargetFolder={pathToDistributionDirectory}`.

> Note: distribution is not completely working yet and needs to be fixed. In the meanwhile you can use ANT to create a SDK from scratch from royale-asjs root folder. Use `ant super-clean` to ensure the folder doesn't contain any stale files that could make the process fail and the `ant all`.

Quick Summary of build steps using the convenient maven wrapper (mvnw) and all available profiles:

```sh
#!/bin/bash
export FLASHPLAYER_DEBUGGER="/Users/christofer.dutz/Devtools/Adobe/Flash/FlashPlayer-32.0/Flash Player.app/Contents/MacOS/Flash Player Debugger"
cd royale-compiler
./mvnw install
cd ../royale-typedefs
./mvnw install
cd ../royale-asjs
./mvnw install -P with-examples,with-distribution,with-ui-testsuite,option-with-swf -Dwebdriver.gecko.driver=/Users/christofer.dutz/Downloads/geckodriver
```
