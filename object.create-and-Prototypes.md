We can have an object that can have a property. Every object also has a prototype that is another object, which can have a different property. We can access that property through that prototype. That prototype can have another prototype. This is how JavaScript accomplishes the idea of prototype inheritance. 
Lets say we have 2 objects: obj1 and obj2. obj2 can point to prototype obj1 and then have access to all it's prototypes and properties. 
![](http://i67.tinypic.com/28s0y1u.jpg)
```javascript
var person = {
  firstName: "",
  lastName: "",
  great: function() {
    return this.firstName + " " + this.lastName;
  }
};
var john = Object.create(person);
john.firstName = "john";
john.lastName = "Doe";

var jane = Object.create(person);
jane.firstName = "jane";
jane.lastName = "Doe";

console.log(john.great());
console.log(jane.great());

```


### This is what happening
![](http://i64.tinypic.com/8y9ybt.jpg)