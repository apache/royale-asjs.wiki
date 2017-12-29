## Building From Source
The Royale SDK can be built using either `ant` or `maven`. Below are instructions for both.

### Ant Build

#### Prerequisites:
1. Java 7 or later should be installed.
2. Apache Ant should be installed.

#### Steps to Build
1. [Clone the Royale Framework repo.](https://github.com/apache/royale-asjs.git)
2. Make sure you are using the `develop` branch.
3. Open the folder of the cloned repo in a terminal.
4. Run `ant all`.

This will clone all the necessary repos and build them all in the correct order. It will also add the necessary files to use the royale-asjs folder as a working SDK. You should be able to point your IDE (i.e. VS Code, Moonshine, Flash Builder, etc.) to the royale-asjs folder and it should be recognized and "just work".

#### Notes
- If you are working on Framework features, once the original `ant all` is run, you should be able to build individual swcs by running ant on the specific project.
- To make changes to the new js swcs available in active projects, you need to clean the project and remove the old .js files in the `bin/js-debug` folder. Those files are not overwritten by default.

### Maven Build
TODO need info from Maven folks.