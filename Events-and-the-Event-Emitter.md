### Event: <br/>
Something that has happened in our app that we can respond to. <br/>
**In node we actually talk about two different kinds of events.<br/>**
System Events:
These events come from C++ core thanks to library **libuv**. It's the c++ library which part of nodeJS that deals with the events coming from computer system like 'finish reading the file', 'file has uploaded already'
Custom Events:
These events are in JavaScript core, it's the java script library of events that deal with the event we create. This is event JavaScript within JavaScript core. 
![](http://i68.tinypic.com/x2802u.jpg)
### Object Properties and Arrays:
```javascript
//Object properties and methods
var obj = {
  greet: "hello"
};
console.log(obj.greet);

//I can also use this sytax
console.log(obj["greet"]);

//I can also do this
var prop = "greet";
console.log(obj[prop]);

//Function and arrays

var arr = [];

arr.push(function() {
  console.log("hello world 1");
});

arr.push(function() {
  console.log("hello world 2");
});

arr.push(function() {
  console.log("hello world 3");
});

arr.forEach(function(item) {
  item();
});
```
### Results:
hello<br/>
hello<br/>
hello<br/>
hello world 1<br/>
hello world 2<br/>
hello world 3<br/>

## Node Event Emitter:
 ### Building own events
### emitter.js
```javascript
//We will use function constructor to make multiple emitter

function Emitter() {
  //It will have one property
  this.events = {};
}

Emitter.prototype.on = function(type, listener) {
  this.events[type] = this.events[type] || [];
  this.events[type].push(listener);
};
//NOw we want to say somethign happened.\

Emitter.prototype.emit = function(type) {
  if (this.events[type]) {
    this.events[type].forEach(function(listener) {
      listener();
    });
  }
};

module.exports = Emitter;

```
### app.js
```javascript
var Emitter = require("./emitter");

var emtr = new Emitter();
emtr.on("greet", function() {
  console.log("Somewhere someone said Hello!");
});

emtr.on("greet", function() {
  console.log("A greeting Occurred!");
});
console.log("Hello");
emtr.emit("greet");

```
### Results:
Hello<br/>
Somewhere someone said Hello!<br/>
A greeting Occurred!<br/>

### NodeJS emitters:
To make nodeJS events we do not need **emitter.js** file and need to do following changes to **app.js**

```javascript
var Emitter = require("events");
```
### Magic String:
A string that has some special meaning in our code. This is bad because it makes it easy for a typo to cause a bug, and hard for tools to help us find it. 

## Inheriting from event emitter

```javascript
var EventEmitter = require("events");
var util = require("util");

function Greetr() {
  this.greeting = "hello world!";
}
//What we doing is that we telling that any object created from Greeter() should have access to prototype properties of event emitter.
util.inherits(Greetr, EventEmitter);

//We can still add our own extra method and properties.

Greetr.prototype.greet = function(data) {
  console.log(this.greeting + " : " + data);
  //since We have access to all EventEmitter properties we can do this.
  this.emit("greet", data);
};

var greeter1 = new Greetr();
greeter1.on("greet", function(data) {
  console.log("someone Greeting!: " + data);
});
greeter1.greet("Kashif");

```
**This is what happening**
![](http://i67.tinypic.com/24m9852.jpg)
![](http://i66.tinypic.com/jj1szq.jpg)
### Simpler example of this inheritance is following. 

```javascript
var util = require('util');

function Person() {
	this.firstname = 'John';
	this.lastname = 'Doe';
}

Person.prototype.greet = function() {
	console.log('Hello ' + this.firstname + ' ' + this.lastname);
}

function Policeman() {
	Person.call(this);
	this.badgenumber = '1234';
}

util.inherits(Policeman, Person);
// So the object created with new Policeman() has all the methods and properties from Person.  
var officer = new Policeman();
officer.greet();
```