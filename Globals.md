### console.time()/console.timeEnd()
Stops a timer that was previously started by calling console.time() and prints the result to stdout:<br/>
```javascript
console.time('100-elements');
for (let i = 0; i < 100; i++) {}
console.timeEnd('100-elements');
// prints 100-elements: 225.438ms
```
### Process
	The process object is a global instance of the EventEmitter class that provides information about, and control over, the current Node.js process. It exposes many properties, methods and events related to controlling system interactions.<br/>
Some of the key elements that we will be using are:<br/>
**process.abort()**
The process.abort() method causes the Node.js process to exit immediately and generate a core file.<br/>

### process.kill()
The process.kill() method sends the signal to the process identified by pid.

Signal names are strings such as 'SIGINT' or 'SIGHUP'. See Signal Events and kill(2) for more information.

This method will throw an error if the target pid does not exist. As a special case, a signal of 0 can be used to test for the existence of a process. Windows platforms will throw an error if the pid is used to kill a process group.

Even though the name of this function is process.kill(), it is really just a signal sender, like the kill system call. The signal sent may do something other than kill the target process.

```javascript
process.on("SIGHUP", () => {
  console.log("Got SIGHUP signal.");
});

setTimeout(() => {
  console.log("Exiting.");
  process.exit(0);
}, 100);

process.kill(process.pid, "SIGHUP");
```

### __filename	
The filename of the code being executed. This is the resolved absolute path of this code file.
For example: if our .js file is located in /Users/pcrawford/ex1.js:
```javascript
console.log(__filename);
```
### setTimeout()
This function will execute a piece of code (function) after a certain delay. It accepts 3 parameters: <br/>
**callback Function:** The function to call when the timer elapses.<br/>
**delay number:** The number of milliseconds to wait before calling the callback<br/>
**[, …arg]** Optional arguments to pass when the callback is called.<br/>
**For example:**
```javascript
// outputs "Hello after 1 second" to the console
setTimeout(function(){
    console.log("Hello after 1 second");
}, 1000);
```

### setInterval()
This function will execute a piece of code (function) after a certain delay and continue to call it repeatedly. It accepts 3 parameters (below) and returns a timeout object<br/>
**callback Function:** The function to call when the timer elapses.<br/>
**delay number:** The number of milliseconds to wait before calling the callback<br/>
**[, …arg]** Optional arguments to pass when the callback is called.<br/>
Note: Unless you want the interval to continue forever, you need to call clearInterval() with the timeout object as a parameter to halt the interval

For example:<br/>
```javascript
var count = 1; // global counter
var maxCount = 5; // global maximum

var myCountInterval = setInterval(function () {
    console.log("Hello after " + (count++) + " second(s)");
    checkMaximum();
}, 1000);

var checkMaximum = function () {
    if (count > maxCount) {
        clearInterval(myCountInterval);
    }
}
```
### require
The require function is the easiest way to include modules that exist in separate files. The basic functionality of require is that it reads a javascript file, executes the file, and then proceeds to return the exports object. More about modules and the require() function discussed below.
```javascript
var readline = require("readline");

var r1 = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});
r1.question("Enter your name: ", function(replyFromUser) {
  console.log("Hello " + replyFromUser);
  //close the readline
  r1.close();
});
```