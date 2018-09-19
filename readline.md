```javascript
var readline = require('readline');

var rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question('Enter Your Name: ', function(answer){
  console.log('Hello ' +  answer);
  rl.close();
});
```
**"Notice the first line of our code invokes the global require() function which returns an object from the core “readline” module, which we store in a variable named “readline”. Now we have access to all of the functionality from the readline module, including an input/output mechanism via the createInterface() method which creates a new Interface instance (named “r1” from above). This exposes a handy method called question() that we can use to capture and output user data at the command prompt."**