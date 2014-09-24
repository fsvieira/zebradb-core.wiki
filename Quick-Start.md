# Quick Start

## Install
Just copy the file: https://github.com/fsvieira/zebrajs/blob/master/lib/variable.js, to a folder and 
include it on your (nodejs) application like this:
`var Variable = require("variable")`

## Tests
A great source of examples are the test file https://github.com/fsvieira/zebrajs/blob/master/test/test.js
* If you want to run the examples:
 * Execute mocha (http://visionmedia.github.io/mocha/).
 * You also will need to install should (https://github.com/visionmedia/should.js).

## Create a variable
There is few options to create a variable:
* No initial values,
 * `var a = new Variable();`
* Variable with initial value "blue",
 * `var a = new Variable({domain: ["blue"]});`
* With more than one possible value,
 * `var a = new Variable({domain: ["blue", "yellow"]});`
* You can also use `var v = Variable.v;` and then:
 * `var a = v();`
 * `var a = v({domain: ["blue"]});`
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

Notice that setNoValue affects domain, meaning that other function like setValue are also affected by it.

## WORK IN PROGRESS :dancer: 
-- Need to finish this documentation, meanwhile check the API ;) 










