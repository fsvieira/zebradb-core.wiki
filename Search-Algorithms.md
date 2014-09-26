Search algorithms can be used with variables to search solutions to problems.
You can easily implement you own algorithms, check backtrack source code (https://github.com/fsvieira/zebrajs/blob/master/lib/backtrack.js). 

Right now there is only one search algorithm implemented, backtrack. 

# backtrack (factory, callback)

* Parameters
  * factory: a variable factory
  * callback: a function that will be called when a solution is found, the callback function will receive an array with all the factory variables.

* Usage:
 <pre>
  var Variables = require("lib/variable");
  var backtrack = require("lib/backtrack");
 
  var factory = new Variables();  
  var v = factory.v;
  
  var a = v({domain: [0, 1]});
  var b = v({domain: [0, 1]});

  function print() {
    console.log(a.getValue() +" "+ b.getValues());
  };

  backtrack (factory, print);
  // Output:
  // 0 0
  // 0 1 
  // 1 0
  // 1 1
 </pre>