## Introduction

### Official

"As an asynchronous event driven JavaScript runtime, Node is designed to build scalable network applications." ([About Node.js page](https://nodejs.org/en/about/))

"Node.js is an open-source, cross-platform JavaScript run-time environment that executes JavaScript code server-side" ([Wikipedia](https://en.wikipedia.org/wiki/Node.js))

### TL;DR

In short **Node.js** is the *runtime environment for server side JS* (and provides quite [a few handy APIs](https://nodejs.org/dist/latest-v8.x/docs/api/) to talk to the OS).

(In layman's term, consider **Node.js** ~= JDK + JRE for JS)

## Concepts / Knowledge

### [Usage](https://nodejs.org/docs/latest-v8.x/api/synopsis.html) / Executing JS files
* In shell, run ```node <filename>.js```
    * As an exercise, try to download this [js file](https://github.com/htbkoo/intro-to-js-react/blob/master/src/nodeBasics/usage/helloworld.js) and run it with node 

### [module system](https://nodejs.org/docs/latest-v8.x/api/modules.html), aka ```require``` / ```module.exports```
* Allow splitting of JS src files into different modules (files)
* Can require
    * your own src files (using relative path)
    * dependencies (after ```npm install```)
    * core modules that come with Node.js
* Only happens **during runtime**
    * so NO checking of existence before runtime
* Based on the [CommonJS spec](https://en.wikipedia.org/wiki/CommonJS)

### [ES6 module system](https://nodejs.org/dist/latest-v8.x/docs/api/esm.html), aka ```import``` / ```export```
* Still experimental API
* Similar to the existing module system, can import other modules
* Existence checking happens **during compilation (more accurately, transpilation) time**
    * so it would fail to compile/transpile if the modules to import cannot be reached

## Others

### Some useful modules / concepts in Node.js that worth highlighting
Note: Though most of the time we do not have to touch these low level API since most functions are available through existing libraries / frameworks.

1. [fs](https://nodejs.org/dist/latest-v8.x/docs/api/fs.html)
2. [https](https://nodejs.org/dist/latest-v8.x/docs/api/https.html) / [http](https://nodejs.org/dist/latest-v8.x/docs/api/http.html)
3. [path](https://nodejs.org/dist/latest-v8.x/docs/api/path.html)
4. [os](https://nodejs.org/dist/latest-v8.x/docs/api/os.html)

# [Next](https://github.com/htbkoo/intro-to-js-react/wiki/npm-basics)