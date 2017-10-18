Everything you do with other types, you can do that with Functions. YOu use functions like strings, numbers etc. You can pass them around, set variables equal to them, put them in arrays and more. A lot of major programming language do not have this feature, JavaScript does. It is incredibly powerful. Functions in JavaScript are **First Class**. <br/>
### Function Expression: <br/>
A block of code that results in a value. Function expression are possible in JavaScript. Functions expressions are possible in JavaScript because functions are first-class in JavaScript. 

```js
function greet(){
    console.log('Hello');
}
greet();

//functions in JavaScript are first class.
function Greetings(fn){
    fn();
}
Greetings(greet);

//Function Expressionk
var greetMe  = function() {
    console.log('Hi Kashif');
}
greetMe();
//Function Expression on the fly
Greetings(
    function(){
        console.log('Hello again Kashif')
    }
);
```