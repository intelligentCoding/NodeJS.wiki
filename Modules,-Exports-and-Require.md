# Modules: <br/>
A module is a reusable block of code hose existence does not accidentally impact other code. Major languages have this feature and JavaScript didn't' have this before. In Fact this is the new feature of JavaScript in ES6 the lattest version. However at the of NodeJS creation JavaScript didn't have it. It didnt' have the ways to protect your code to be able to write your code in module like format. There was a work around but it wasn't officially supported part of the language. SO NodeJS needed to give us the ability to built code Modules, reusable blocks that wouldn't impact other codes in rest of an application. <br/>
### CommonJS Modules:<br/>
It is an agreed upon standard for how code modules should be structured. It is set of standards. <br/>
## Module Example<br/>
greetings.js This files has a module that it exports. <br/>
```js
var greet = function (){
    console.log('Hell0 People');
}
module.exports = greet;
```
app1.js is a file that imports that file and uses it. <b/>
```js
var greet2 = require('./greetings.js');
greet2();
```

**require is a function, that you pass a 'path' to and module.exports is what the require function returns.** This works because your code is actually wrapped in a function that is given these things as function parameters. 