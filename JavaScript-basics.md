## Advantages (history omitted) of JavaScript (JS)
Not going to talk about history and facts that would only make everyone falls asleep. :)

Only briefly writing down a few advantages and features:
1. The de-facto language for client side scripting language in web application
2. Thanks to [Node.js](https://en.wikipedia.org/wiki/Node.js) and the [V8 engine](https://en.wikipedia.org/wiki/Chrome_V8), JavaScript also became a popular language as a server side programming language
3. Huge number for libraries and frameworks available through [npm](https://www.npmjs.com/)
4. Optional static type checking available with [TypeScript](http://www.typescriptlang.org/) (strongly recommended) or [Flow](https://flow.org/)
5. [Flexible language paradigm](https://en.wikipedia.org/wiki/JavaScript) (e.g. function as first class object, prototype based inheritance)

## Basics (assumed you have some experience in programming - e.g. OOP languages such as Java, C#)
Note: Not going through low level details here - [MDN web docs](https://developer.mozilla.org/bm/docs/Web/JavaScript), [Stack Overflow](https://stackoverflow.com/) and [Google](http://lmgtfy.com/?q=Google) can probably help you better for that case

1. Similar to other programming language
    1. e.g. syntax, the concept of statement, assignment, arithmetic operations, conditional, loops. 
    2. [Example available here in this repository](https://github.com/htbkoo/intro-to-js-react/tree/master/src/jsBasics/basics/one)
        1. The js file can be run by running the command ```node <filename>.js``` in shell.                  
        2. Alternatively, a JS REPL is available in the console of the developer tools in any modern browsers.
2. Types
    1. Does have [types (primitives and objects)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#Data_structures_and_types) 
    2. But is [dynamically typed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#Data_type_conversion) which means variables can be assigned with values of any types
3. Functions 
    1. Functions are also objects 
    2. Functions can be defined (nearly) anywhere - which means, more usefully, functions can be nested (to any levels) to share context
    3. [Examples](https://github.com/htbkoo/intro-to-js-react/tree/master/src/jsBasics/basics/three)
4. Automated Testing frameworks available - covered [here](https://github.com/htbkoo/intro-to-js-react/wiki/JavaScript-basics#automated-testing-js-related)
5. Some concepts unique to JS would be covered separately, e.g. 
    1. Equality comparisons and sameness (aka ```==``` vs ```===```)
    2. context (aka "```this```")
    3. Some basic but useful ES6 (and ES6+) new features 
    4. binding/scope (aka ```var``` vs ```let```)
6. If time allows, these slightly more advanced concept will also be covered, e.g. 
    1. asynchronous/Promise/await
    2. prototype
    3. function/closure in more details
    4. event-based programming
    5. worker model 

## Automated Testing (JS related)
Note: Does not cover [basic concepts and advantages of automated testing](http://lmgtfy.com/?q=automated+testing), here only some simple concepts related to JS and the frameworks I had used (opinionated) are covered.

### [Usages, Details and Examples](https://github.com/htbkoo/intro-to-js-react/tree/master/src/jsBasics/testing#javascript-automated-testing)
The above link points to a README page with more details and there are examples in the same folder

#### Frameworks used
1. Test framework / runner - [mocha](https://mochajs.org/)
2. Assertion framework - [chai](http://www.chaijs.com/)
3. Mocking framework - [sinon](http://sinonjs.org/)   

#### Alternative framework - [Jest](https://facebook.github.io/jest/)
1. Pros
    1. Isolated environment for each test
    2. Snapshot testing
2. Cons
    1. Slower start up time to run test for me for small number of tests
    2. [withArgs in mocking not available](https://stackoverflow.com/a/41697965)
    
## [Exercises](https://github.com/htbkoo/intro-to-js-react/tree/master/src/exercises)
Let's do some simple exercises by fixing the tests under the folder at the above link! 
 
    
# [Next](https://github.com/htbkoo/intro-to-js-react/wiki/React-basics) 