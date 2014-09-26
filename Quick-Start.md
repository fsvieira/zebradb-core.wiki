# Quick Start

## Install
Just copy the contents of folder: https://github.com/fsvieira/zebrajs/blob/master/lib/ and 
include 'variables.js' or other file that you need to your (nodejs) application like this:
`var Variable = require("variable")`

## Tests
A great source of examples are the test file https://github.com/fsvieira/zebrajs/blob/master/test/test.js
* If you want to run the examples:
 * Execute mocha (http://visionmedia.github.io/mocha/).
 * You also will need to install should (https://github.com/visionmedia/should.js).

## Create a variable factory
After including variable lib you will need to create a variable factory, the factory allows you to create variables and it manages the variables.

<pre>
var Variables = require("lib/variable");
var factory = new Variables();
</pre>

## Create a variable
To create a variables use factory method v, for convenience I normally do this:
<pre>
var v = factory.v;
</pre>

Now I can use v directly, there is few options to create a variable:
* No initial values,
 * `var a = v();`
* Variable with initial value "blue",
 * `var a = v({domain: ["blue"]});`
* With more than one possible value,
 * `var a = v({domain: ["blue", "yellow"]});`
* Values don't need to be strings they can be anything (except probably NaN, and avoid undefined):
 * `var a = v({domain: [1]});`
 * `var a = v({domain: [1, 2]});`

## Get variable value
Use getValue() to get variable value:

* Variable with no value will return undefined,
 * `var a = v(); console.log(a.getValue()); // undefined`
* Variable with more than one possible value will also return undefined,
 * `var a = v({domain: ["blue", "yellow"]}); console.log(a.getValue()); // undefined`
* Only variables with domain length equal to 1 will return !== undefined.
 * `var a = v({domain: ["blue"]}); console.log(a.getValue()); // blue`

## Set variable value
Use setValue(value) to set variable value.
A value can only be set if its on the variable domain, or domain is undefined and it doesn't break any constrain. 

* Set value on variable with no domain/value 
 * `console.log(v().setValue("blue")); // true`
* Set value on variable with domain,
 * `console.log(v(["blue", "yellow"]).setValue("blue")); // true, and domain=["blue"]`
 * `console.log(v(["red", "yellow"]).setValue("blue")); // false, blue is not on domain`
 * `console.log(v(["blue"]).setValue("blue")); // true, and domain remains ["blue"]`
 * `console.log(v(["yellow"]).setValue("blue")); // false, variable already set to "yellow"`

## Restrict variable values (Set No Values)
Use setNoValue(value) to constrain variable to not ever get that value,

* Set no value on variable with no domain/value
 * `console.log(v().setNoValue("blue")); // true`
* Set no value on variable with domain,
 * `console.log(v(["blue", "yellow"]).setNoValue("blue")); // true, and domain=["yellow"]`
 * `console.log(v(["red", "yellow"]).setNoValue("blue")); // true, but domain remains the same`
 * `console.log(v(["blue"]).setNoValue("blue")); // false, value already set to "blue"`

Notice that setNoValue affects domain, meaning that other functions like setValue are also affected by it.

## Unify
Variable unification is similar to equal operation, you can unify two variables using the unify() function.
When variable is successfully unified they behave as being the exactly same variable, so they share same domain/value and restrictions.

* Unify two simple variables,
 * `console.log(v().unify(v())); \\ true`
 * `console.log(v(["blue"]).unify(v())); \\ true, and domain=["blue"]`
 * `console.log(v(["blue"]).unify(v(["blue"]))); \\ true`
 * `console.log(v(["blue", "yellow"]).unify(v(["blue", "yellow"]))); \\ true and domain=["blue", "yellow"]`
* Unify two variables with different domain, 
 * `console.log(v(["blue", "red"]).unify(v(["blue", "yellow"]))); \\ true and domain=["blue"]`
 * `console.log(v(["blue", "yellow", "red"]).unify(v(["blue", "yellow"]))); \\ true and domain=["blue", "yellow"]`
* Unify two variables with excluding domains,
 * `console.log(v(["blue"]).unify(v(["yellow"]))); \\ false`, variables will never be equal, 
 * `console.log(v(["blue", "yellow"]).unify(v(["red", "white"]))); \\ false`, variables will never be equal because domains has no common values.

## NotUnify
Variable not unify is similar to not equal operation, it places a constrain on both variables to never have the same value. 

* notUnify simple variables,
 * `console.log(v().notUnify(v())); \\ true`
 * `var b=v(); console.log(v(["blue"]).unify(b)); \\ true`, variable b cant ever be equal to "blue" 
 * `console.log(v(["blue"]).unify(v(["blue"]))); \\ false`, both variables have same value blue...
 * `console.log(v(["blue", "yellow"]).unify(v(["blue", "yellow"]))); \\ true` if one of the variables takes value "blue" the other will take remaining value "yellow".

notUnify function checks reference and value constrains, if none of constrains are break the notUnify is successfully. 

* notUnify, fail by reference, 
  * a = b and b = c, so a cant be not equal to c: 
  <pre>
      var a = v(), b = v(), c = v();
      a.unify(b); b.unify (c);
      console.log(a.notUnify(c)); // false, a = b; b = c so a = c; 
    </pre> 
* notUnify, fail by value, 
  * a = 1 and b = 1, so a is equal to b and cant be not equal: 
  <pre>
      var a = v({domain: ["blue"]}), b = v({domain: ["blue"]});
      console.log(a.notUnify(b)); // false, a = 1; b = 1 so a = b; 
    </pre> 

## Save and Load variables
Sometimes we want to be able to save variables state and restore them, for example if we want to implement a backtrack algorithm we need to be able to save variable state before trying some values and when we are done we need to restore the previews state of variables.
To do that we can use the factory.save() and factory.load() functions.

Example:
<pre>
var v = factory.v;
var a=v();
var b=v();

console.log(a.getValue()); // undefined
console.log(b.getValue()); // undefined

// save variables state,
factory.save();
a.setValue("blue");
console.log(a.getValue()); // blue
console.log(b.getValue()); // undefined

// save variable state again,
factory.save();
b.setValue("yellow");
console.log(a.getValue()); // blue
console.log(b.getValue()); // yellow

// restore to previews saved state,
factory.load();
console.log(a.getValue()); // blue
console.log(b.getValue()); // undefined

// restore to init state,
factory.load();
console.log(a.getValue()); // undefined
console.log(b.getValue()); // undefined
</pre>

## Listen to events
To listen to a variable value set event we use onvalue(), to listen to domain change ondomain().
Domain change events also fires when a value is set.

Example: 
<pre>
var a = v({domain: ["yellow", "red", "blue"]});
a.ondomain(function (a, domain) {
  console.log("The domain has changed!! d=" + domain)
});

a.ondomain(function (a, domain) {
  console.log("Fire other domain change function!! d=" + domain);
});

a.onvalue (function (a, value) {
 console.log("Variable value is set!! v=" + value);
});

a.setNoValue("blue"); // domain changes and fires domain events,
a.setNoValue("red"); // domain changes to ["yellow"], variable value is set to "yellow", fire domain and value events.
</pre>

## Search Algorithms
Search methods can be used with variables to find solutions to problems, check [Search Algorithms](Search Algorithms)

## Conclusion
Variables provide you with a basic tool of constrain problem solver, letting the user to implement the problem solution as they see fit.











