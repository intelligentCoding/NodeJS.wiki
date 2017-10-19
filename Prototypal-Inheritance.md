### Inheritance: <br/>
THis is when one object gets access to the properties and methods of another object. <br/>
Function Constructor: <br/>
A normal function that is used to construct objects. The 'this' variable points a new empty object, and that object is returned from the function automatically. 
```js
function person(fname, lname){
    this.firstName = fname;
    this.lastName  = lname;

}

person.prototype.greet = function(){
    console.log('hello, ' + this.firstName + ' ' + this.lastName);
}

var kash = new person('kashif', 'Mahmood');
kash.greet();

var parth = new person('parth', 'patel');
parth.greet();

//We can actually look at the prototype of an object. 
console.log(kash.__proto__);
console.log(parth.__proto__);
//we can also find if two objects have same prototype. 
//this will return true if they are the same prototype. 
console.log(kash.__proto__ === parth.__proto__);
```