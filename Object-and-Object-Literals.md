### Objects: <br/>
<br/>Object is nothing but a collection of Name/Values pairs. The simplest definition when talking about JavaScript. Another way to think about it is that an object sits in memory and points at other objects or other values, it might be a primitive value like numbers and strings or object which are another collection of name/value pairs. A value might be a function, when a function is attached to a an object we call it a **"Method"**. <br/>
### Object Literal:<br/>
Name valued pairs separated by commas and surrounded by curly braces. This is just a quick, shorthand way to create JavaScript objects in code. 
```js
var person = {
    firstName:'John',
    lastName: 'Doe',
    greet: function(){
        console.log('Hello,' + this.firstName + ' ' + this.lastName)
    }
    
}
person.greet();
console.log(person['firstName']);
```