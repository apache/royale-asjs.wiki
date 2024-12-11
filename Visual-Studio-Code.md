- Download and install [Visual Studio Code](https://code.visualstudio.com/).

- Install the [ActionScript & MXML extension for VSCode](https://marketplace.visualstudio.com/items?itemName=bowlerhatllc.vscode-as3mxml) by Bowler Hat LLC. (Searching within VSCode's **Extensions** view is the easiest way to do this.)

- In the **Explorer** view, if no workspaces are currently open, there should be a **Create ActionScript Project** button.

  <img src="https://github.com/user-attachments/assets/d5ba566a-4882-474e-a98f-bf1420092e2d" height="250" alt="Create ActionScript Project button in Visual Studio Code's Explorer">

  (Alternatively, go to the **View** menu and choose **Command Palette…**. Search for and run the **ActionScript: Create New Project…** command.)

  <img src="https://github.com/user-attachments/assets/24f2f3df-30cd-484c-b634-438f286c8462" height="100" alt="ActionScript: Create New Project in Visual Studio Code's Command Palette">

- The command will ask you to select a directory for your new ActionScript project.

- Then, the command will ask you to [select the Apache Royale SDK for your workspace](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code).

- The project will open automatically. It should have a directory structure similar to the following.

      MyRoyaleProject/
      |
      + -- .vscode/
      |    |
      |    \ -- settings.json
      |
      + -- libs/
      |
      + -- src/
      |    |
      |    \ -- MyRoyaleProject.mxml
      |
      + -- asconfig.json

  - The file '*asconfig.json*' will contain:

    ```json
    {
        "config": "royale",
        "compilerOptions": {
            "targets": [
                "JSRoyale"
            ],
            "source-path": [
                "src"
            ],
            "library-path": [
                "libs"
            ]
        },
        "mainClass": "MyRoyaleProject"
    }
    ```

  - The '*.mxml*' file in the '*src*' directory will contain:

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <js:Application xmlns:fx="http://ns.adobe.com/mxml/2009"
                    xmlns:js="library://ns.apache.org/royale/basic">
        <fx:Declarations>
        </fx:Declarations>

        <js:valuesImpl>
            <js:SimpleCSSValuesImpl/>
        </js:valuesImpl>

        <js:initialView>
            <js:View>
                <js:Label text="Hello, Apache Royale!"/>
            </js:View>
        </js:initialView>

        <fx:Script>
            <![CDATA[

            ]]>
        </fx:Script>
    </js:Application>
    ```

- Select `Tasks > Run Build Task...` to build. Or use the <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> keyboard shortcut (or <kbd>Command</kbd>+<kbd>Shift</kbd>+<kbd>B/<kbd> on macOS).

- Open `bin/js-debug/index.html` or `bin/js-release/index.html` in your browser and you should see the "Hello, Apache Royale!" message.

For instructions on more integrated debugging, please refer to the extension documentation for [Chrome](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Google-Chrome), [Firefox](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Mozilla-Firefox) or [Node JS](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Node.js).