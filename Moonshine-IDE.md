Follow these instructions to use [Moonshine IDE](http://moonshine-ide.com/) for developing Apache Royale applications. 

Moonshine IDE [1.7.0](https://github.com/prominic/Moonshine-IDE/releases/tag/v1.7.0) partially support Apache Royale. In the upcoming version 1.8.0, the existing issues should be fixed.

If you find any problems or would like to propose new features in Moonshine IDE, please raise a new issue on the project's [GitHub](https://github.com/prominic/Moonshine-IDE/issues).

# Add the Royale SDK
  1. Start Moonshine IDE and open its settings by clicking "**File**" menu and "**Settings**".
  2. Navigate to the "**Default SDK**".
     - In the "**Default Apache Flex or FlexJS SDK**" section, choose "**Change**".
     - Click on the "**+**" button to locate the directory of the downloaded SDK.

### Notable Known Issues
Moonshine IDE currently is not fully compatible with Apache Royale compiler, because Nightly build include `fxg-base-class` option that did not exists in compiler 0.8.0 which has been used in IDE for code completion support. A temporary workaround which allows to have full experience of usage is to remove line `<fxg-base-class>flash.display.Sprite</fxg-base-class>` from file `frameworks\flex-config.xml` downloaded Royale SDK.

# Create Royale project
  1. In the "**Home**" tab, choose "**Flex Browser Project(FlexJS)**".
  2. Choose from drop down list "**Select Template Type**" - "**Royale Browser Project**"
  3. Click on the "**Create**" button.

# Open Royale project from the existing source
  1. In the "**Home**" tab, choose "**Open Apache Flex/JS Project...**" and select the folder with your project. Moonshine will ask you the following question:

    > This directory is missing the Moonshine project configuration files. 
    > Do you want to generate a new project by locating existing source?

  2. In the "**Select Template Type**" section, choose "**Flex Browser Project (FlexJS)**".
  3. Make sure that you have a "**Project with existing source**" selected.
  4. Locate "**Main source folder**".
  5. Locate "**Main application file**".
  6. Click on the "**Create**" button.

# Build Royale project
Assuming that you have already opened a project in Moonshine IDE, you have a couple of options to build a project.

  * If you would like to build a project for SWF application, go to the "**Project**" menu and choose "**Build Project**" or "**Build & Run**".
  * If you would like to build a project for JavaScript application, go to the "**Project**" menu and choose "**Build as JavaScript**" or "**Build & Run as JavaScript**".