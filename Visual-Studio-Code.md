- Download and install [Visual Studio Code](https://code.visualstudio.com/)

- Install Josh Tynjala's [asconfigc](https://www.npmjs.com/package/asconfigc), a command line utility for compiling AS/MXML projects (as of version 0.9.0 this step is optional as asconfigc is now included in the extension.)

- Install the [AS3 & MXML VSCode Extension](https://as3mxml.com) by the same author. (Searching within VS Code is the easiest way to do this.)

- Select a workspace in VSCode

- [Select Apache Royale SDK for workspace](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/Choose-an-ActionScript-SDK-for-the-current-workspace-in-Visual-Studio-Code)

- Set up project: (Note: [Yeoman can be used to automate this step](https://github.com/BowlerHatLLC/generator-flexjs).) _The linked project is no longer active and was created for FlexJS. It should be easy to make it compatible with Royale._

      project
      |
      + -- src
      |    |
      |    \ -- HelloRoyale.mxml
      |
      + -- asconfig.json

  - in '*asconfig.json*':

    ```json
    {
        "compilerOptions": {
            "source-map": true,
            "targets": [
                "JSRoyale"
            ]
        },
        "files": [
            "src/HelloRoyale.mxml"
        ]
    }
    ```

  - in '*src/HelloRoyale.mxml*'

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <js:Application xmlns:fx="http://ns.adobe.com/mxml/2009" xmlns:js="library://ns.apache.org/royale/express">
    	<js:initialView>
    		<js:View>
    			<js:Label text="Hello World" x="100" y="100"/>
    		</js:View>
    	</js:initialView>
    </js:Application>
    ```

- Select `Tasks > Run Build Task...` to build (or equivalent shortcut).

- Open `bin/js-debug/index.html` or `bin/js-release/index.html` in your browser and you should see "Hello World".

For instructions on more integrated debugging, please refer to the extension documentation for [Chrome](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Google-Chrome), [Firefox](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Mozilla-Firefox) or [Node JS](https://github.com/BowlerHatLLC/vscode-as3mxml/wiki/Debug-a-transpiled-ActionScript-project-in-Visual-Studio-Code-with-Node.js).