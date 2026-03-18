Apache Royale release builds use Google's Closure Compiler with its ADVANCED_OPTIMIZATIONS mode to minimize the generated JavaScript. It is possible to configure it to use SIMPLE_OPTIMIZATIONS or WHITESPACE_ONLY instead, which are less aggressive. 

We have a _-js-compiler-option_ option in Royale to pass options to the Closure Compiler:

`-js-compiler-option+="--compilation_level SIMPLE_OPTIMIZATIONS"`

Extensive minification documentation for Royale is [here](https://apache.github.io/royale-docs/create-an-application/optimizations/minification)