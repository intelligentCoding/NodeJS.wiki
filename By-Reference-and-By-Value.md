**Primitive Value:** <br/>
A type of data that represents a single value. Like a number or a string. In other words, not an object. 
```js
// pass by value
function change(b){
    b = 2;
}
var a = 1 ;
change(a);
console.log(a);
//what would be the value of a?
 //It will be one, because when we passed a to the funciont
 // b became the copy of a, and didn't impact the value of a.

 function changeObj(d) {
     d.prop1 = function(){

     };
     d.prop2 = {};
 }
 var c = {};
 c.prop1 = {};
 changeObj(c);
 console.log(c);
 // result -> { prop1: [Function], prop2: {} }
 //The reason the value of c changed because whenever you pass in an object to a 
 //function and change properties or add properties, that change will be reflected
 //on the value of object c outside.  
```