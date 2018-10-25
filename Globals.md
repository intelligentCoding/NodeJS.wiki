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

###process.kill()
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