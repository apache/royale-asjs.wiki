# Set up your system

Your system will need to have the following tools available/installed:
- [Java](https://github.com/apache/royale-asjs#java)
- [Ant](https://github.com/apache/royale-asjs#ant)
- [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Node and npm](https://docs.npmjs.com/getting-started/installing-node)
- [make](https://www.google.com/search?q=install+make)
- [Cmake](https://cmake.org/download/)
  - **PATH**

    Add the bin directory of CMake to the PATH:

    On a Mac, set PATH to
    ```bash
    export PATH=/Applications/CMake.app/Contents/bin:$PATH
    ```

# Get and build the code

To use *as2wasm* you need to get and partially build a git repo:

```bash
git clone https://github.com/apache/royale-asjs.git
cd royale-asjs
git checkout feature/as2wasm
git pull
cd as2wasm
npm run build
```

> Note: the build will take a long time to finish!

### Global var

- For now, create a system variable *WAT2WASM_HOME* and set it to the absolute path of the *wat2wasm* binary the setup just created (e.g. '/usr/local/lib/node_modules/webassembly-binary-toolkit/wabt/bin'). This should not be needed for the final version...

# Your first *as2wasm* project

## Create a project

```bash
cd royale-asjs/as2wasm
npm run create-project -- -dir=[root dir] -name=[project name]
```

## Build your project

```bash
cd [root dir] /[project name]
npm run build
```
