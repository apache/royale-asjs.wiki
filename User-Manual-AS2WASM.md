# Prepare
## Set up your system

Install [Node.js and NPM](https://nodejs.org/en/download/).

Next, set up the requirements for the Royale ASJS SDK, following [these instructions](https://github.com/apache/royale-asjs#prerequisites).

## Get the code

To use Royale WAST you need - for now - to get and set up 2 git repos:

```bash
git clone https://github.com/apache/royale-compiler.git royale-compiler
cd royale-compiler
git checkout feature/wast
cd ..
git clone https://github.com/apache/royale-asjs.git royale-asjs
cd royale-asjs
git checkout feature/wast
```

## Build the code

Now we build all the projects in the repos by running:

```bash
ant super-clean all
```

> Note: I get build fails during some of the asjs framework project tests. I locally commented out or removed these bits of code:
> 
> - comment out the ant task in the 'CoreTest' target in *frameworks/build.xml*
> - remove the 'test' dependency from the 'main' target in *frameworks/projects/Basic/build.xml*

## WAT2WASM

The compiler puts out '.wat' files (WebAssembly Text format). In order to compile these files into the binary '.wasm', we have to use the *wat2wasm* tool.

This tool is currently only available as source code. This means that it will have to be compiled on your system. For this you'll need to have the following tools installed: [make](https://www.google.com/search?q=install+make) and [CMAKE](https://cmake.org/download/). Make sure that CMAKE is on your PATH ("export PATH=/Applications/CMake.app/Contents/bin:$PATH"), then run:

```bash
npm install -g webassembly-binary-toolkit
```

> Note: this will take a considerable amount of time to finish!

# Your first Royale AS2WASM project

## Build the 'wastc' compiler

```bash
cd royale-asjs/wast
npm run dev-build
```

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
