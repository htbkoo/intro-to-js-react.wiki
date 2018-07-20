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

#### REPL
Alternatively, JavaScript could be run in the following virtual environments as well:
* run ```node``` in the command prompt
* run 'Developers Tool' in the browsers

### [module system](https://nodejs.org/docs/latest-v8.x/api/modules.html), aka ```require``` / ```module.exports```
* Allow splitting of JS src files into different modules (files)
* Can require
    * your own src files (using relative path)
    * dependencies (after [```npm install```](https://github.com/htbkoo/intro-to-js-react/wiki/npm-basics#npm-i))
    * core modules that come with Node.js
* Only happens **during runtime**
    * so NO checking of existence before runtime
* Based on the [CommonJS spec](https://en.wikipedia.org/wiki/CommonJS)

##### [ES6 module system](https://nodejs.org/dist/latest-v8.x/docs/api/esm.html), aka ```import``` / ```export```
    * Still experimental API
    * Similar to the existing module system, can import other modules
    * Existence checking happens **during compilation (more accurately, transpilation) time**
        * so it would fail to compile/transpile if the modules to import cannot be reached

### [ES6](https://www.ecma-international.org/ecma-262/6.0/), aka ES2015
* **ES** is the short form of [**ECMAScript**](https://en.wikipedia.org/wiki/ECMAScript) which is the language specification the JS bases on
* **ES6** is the 6th edition of the ES spec which comes with lots of useful new features, e.g. 
    * [Arrow functions](http://es6-features.org/#ExpressionBodies)
    * [Template Literals](http://es6-features.org/#StringInterpolation)
    * [Class](http://es6-features.org/#ClassDefinition)
    * [let](http://es6-features.org/#BlockScopedVariables) and [const](http://es6-features.org/#Constants)
    * [Array, Object and argument Destructuring](http://es6-features.org/#FailSoftDestructuring)
    * [Import and Export](http://es6-features.org/#ValueExportImport)
    * [Promise](http://es6-features.org/#PromiseUsage)
* Getting [more native support](https://caniuse.com/#search=arrow%20functions) in latest browsers
    * However, [Transpiling](https://github.com/htbkoo/intro-to-js-react/wiki/Node.js-basics#transpiling) is necessary in order to support legacy browsers (e.g. IE11) or to use latest features

#### [Transpiling](https://en.wiktionary.org/wiki/transpile)
* In short, "transpiling" means translating from one high-level languages to another high-level languages 
* In this case for ES6, it is transpiling from **ES6** (or **React JSX** or **ES6+** or **TypeScript**) into ES5 which is supported by all browsers that are not ancient
    * One popular transpiler for ES6+ is [Babel](https://babeljs.io/)
        * You can [try it out here](https://babeljs.io/repl/)

## Others

### Some useful modules / concepts in Node.js that worth highlighting
Note: Though most of the time we do not have to touch these low level API since most functions are available through existing libraries / frameworks.

1. [fs](https://nodejs.org/dist/latest-v8.x/docs/api/fs.html)
2. [https](https://nodejs.org/dist/latest-v8.x/docs/api/https.html) / [http](https://nodejs.org/dist/latest-v8.x/docs/api/http.html)
3. [path](https://nodejs.org/dist/latest-v8.x/docs/api/path.html)
4. [os](https://nodejs.org/dist/latest-v8.x/docs/api/os.html)

# [Next](https://github.com/htbkoo/intro-to-js-react/wiki/npm-basics)