# Prepare
## Set up your system

Your system will need to have the following tools available/installed:
- [Java](https://github.com/apache/royale-asjs#java)
- [Ant](https://github.com/apache/royale-asjs#ant)
- [Node and npm](https://docs.npmjs.com/getting-started/installing-node)
- [playerglobal.swc](https://github.com/apache/royale-asjs#playerglobalswc)

### *make* and *CMake*

The build of *wat2wasm* requires *make* and *CMake* to be installed on your computer:

make: <https://www.google.com/search?q=install+make>

Cmake: <https://cmake.org/download/>

- **PATH**

  Add the bin directory of CMake to the PATH:

  On a Mac, set PATH to
  ```bash
  export PATH=/Applications/CMake.app/Contents/bin:$PATH
  ```

### *wat2wasm*

The compiler puts out '.wat' files (WebAssembly Text format). In order to compile these files into the binary '.wasm', we have to use the *wat2wasm* tool.

```bash
npm install -g webassembly-binary-toolkit
```

> Note: this will take a considerable amount of time to finish!

## Get and build the code

To use Royale WAST you need - for now - to get and (partially) build 2 git repos:

```bash
git clone https://github.com/apache/royale-compiler.git royale-compiler
cd royale-compiler
git checkout feature/wast
ant sdk
cd ..
git clone https://github.com/apache/royale-asjs.git royale-asjs
cd royale-asjs
git checkout feature/wast
cd wast
npm run dev-build
```

# Your first Royale AS2WASM project

## Create a project

```bash
cd royale-asjs/wast
npm run create-project -- -dir=[root dir] -name=[project name]
```

## Build your project

```bash
cd [root dir] /[project name]
npm run build
```
