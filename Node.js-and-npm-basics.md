## Node.js

### Introduction

#### Official

"As an asynchronous event driven JavaScript runtime, Node is designed to build scalable network applications." ([About Node.js page](https://nodejs.org/en/about/))

"Node.js is an open-source, cross-platform JavaScript run-time environment that executes JavaScript code server-side" ([Wikipedia](https://en.wikipedia.org/wiki/Node.js))

#### TL;DR

In short **Node.js** is the *runtime environment for server side JS* (and provides quite [a few handy APIs](https://nodejs.org/dist/latest-v8.x/docs/api/) to talk to the OS).

(In layman's term, consider **Node.js** ~= JDK + JRE for JS)

### Concepts / Knowledge

#### [module system](https://nodejs.org/docs/latest-v8.x/api/modules.html), aka ```require```

#### [Usage](https://nodejs.org/docs/latest-v8.x/api/synopsis.html) / Executing JS files

### Others

#### Some useful modules / concepts in Node.js that worth highlighting
Note: Though most of the time we do not have to touch these low level API since most functions are available through existing libraries / frameworks.

1. [fs](https://nodejs.org/dist/latest-v8.x/docs/api/fs.html)
2. [https](https://nodejs.org/dist/latest-v8.x/docs/api/https.html) / [http](https://nodejs.org/dist/latest-v8.x/docs/api/http.html)
3. [path](https://nodejs.org/dist/latest-v8.x/docs/api/path.html)
4. [os](https://nodejs.org/dist/latest-v8.x/docs/api/os.html)

## npm (formerly known as node package manager)

### Introduction

#### Official

"What is npm?

 Use npm to install, share, and distribute code; manage dependencies in your projects; and share & receive feedback with others." ([npm official website](https://www.npmjs.com/))

"npm is a package manager for the JavaScript programming language. It is the default package manager for the JavaScript runtime environment Node.js." ([Wikipedia](https://en.wikipedia.org/wiki/Npm_(software)))

#### TL;DR

In short **npm** is the *package manager* for server-side JS (to manage dependencies of the JS project).

(In layman's term, consider **npm** ~= maven/gradle with a easy-to-use CLI to install/upgrade/uninstall the dependencies for JS.

And the dependencies and some useful metadata are listed in a file called called ```package.json``` ~= ```POM.xml``` / ```build.gradle```.)

### Concepts / Knowledge

#### Most Useful commands

##### npm i

##### npm i -P ```<package_name>```
###### npm i -S ```<package_name>```

##### npm i -D ```<package_name>```

##### npm i -g ```<package_name>```

##### npm uninstall

* ```npm``` : the binary for npm 
* ```i``` : short form of ```install``` - running without any flag will trigger installation of dependencies into **node_modules/** folder according to ```package.json```
* ```-S``` : short form of the flag ```--save``` - install the specific npm package and add it to *dependency*
    * As of 11-Jun-2018, apparently ```-S``` is [replaced by ```-P```](https://docs.npmjs.com/cli/install) which is the short form of ```--save-prod```
    * Nowadays I use [yarn](https://yarnpkg.com/lang/en/) instead so I am not aware of the above update :)  
* ```-D``` : short form of the flag ```--save-dev``` - install the specific npm package and add it to *devDependency*
* ```-g``` : short form of the flag ```--global``` - install the specific npm package **globally**; usually this is used for **cli** of libraries
* ```uninstall``` : uninstall the specific npm package; can apply flags (```-P```, ```-D```, ```-g```) in the same way for install  
* ```<package_name>```: the npm package to install/uninstall ; delimit multiple ```<package_name>``` by "whitespace" to install/uninstall multiple packages 

#### [```package.json```](https://docs.npmjs.com/getting-started/using-a-package.json#working-with-packagejson)
* manages, e.g. dependencies and scripts, for a project
* lists the packages that your project depends on
* allows you to specify the versions of a package that your project can use using semantic versioning rules
* makes your build reproducible, and therefore much easier to share with other developers
* must have:
    * "name"
        * all lowercase
        * one word, no spaces
        * hyphens and underscores allowed
    * "version"
        * in the form of x.x.x
        * follows semver spec

#### [Versions](https://docs.npmjs.com/getting-started/semantic-versioning)
* support the form of x.x.x (more intuitive and thus preferable personally), e.g.
    * 1.x.x allows all versions with major version 1 (e.g. 1.2.0, 1.0.5, 1.20.3) but not others (e.g. 2.3.1, 0.2.5, 0.1.0)
    * 2.2.x allows all versions major version 2 AND minor version 2 (e.g. 2.2.0, 2.2.5, 2.2.10) but not others (e.g. 2.1.5, 2.3.5, 1.3.0, 3.5.1)
* good to know the other form which uses ```^``` and ```~```
    * ```^``` : include everything greater than a particular version in the same major range
    * ```~``` : include everything greater than a particular version in the same minor range
* more details explained perfectly in this [version calculator](https://semver.npmjs.com/)

# [Next](https://github.com/htbkoo/intro-to-js-react/wiki/React-basics)