- Download and install [Visual Studio Code](https://code.visualstudio.com/)

- Install Josh Tynjala's [asconfigc](https://www.npmjs.com/package/asconfigc), a command line utility for compiling AS/MXML projects (as of version 0.9.0 this step is optional as asconfigc is now included in the extension.)

- Install the [AS/MXML VSCode Extension](https://nextgenactionscript.com) by the same author. (Searching within VS Code is the easiest way to do this.)

- Select a workspace in VSCode

- Select SDK for workspace

- Set up project: (Note: [Yeoman can be used to automate this step](https://github.com/BowlerHatLLC/generator-flexjs).)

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

  - in '*src/HelloFlexJS.mxml*'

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

- Select the Debug panel in VSCode and hit the green arrow to build and run the application.

- Et voila: "Hello World" in your browser!
