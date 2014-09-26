# Variable API
* [Initialization](#initialization)
 * [new Variables()](#new-variables)
* [Factory Functions](#factory-functions)
 * [v()](#voptions)
 * [save(), load() and pop](#save-load-and-pop)
 * [getVars()](#getvars)
* [Variable Methods](#variable-methods)
 * [getValue()](#getvalue)
 * [getValues()](#getvalues)
 * [unify()](#unifyv)
 * [notUnify()](#notunifyv)
 * [setValue()](#setvaluevalue)
 * [setNoValue()](#setnovaluevalue)

* [Events](#events)
 * [onvalue()](#onvaluefn)
 * [ondomain()](#ondomainfn)

# Initialization
## New variables
After `var Variables = requeire("lib/variable")` you can create a variable factory like this:
* `var factory = new Variables();`
  * factory provides methods to create and manage variables.

# Factory Functions
## v(options)

Use v(options) to create a new variable. 
* Returns the a new variable.
* Options 
 * domain: array of possible values for the variable. If as only one value then it will be also the variable value.

* Usage: 
 * `var a = factory.v()`
 * `var a = factory.v({domain: ["blue"])`, variable has "blue" value and domain ["blue"],
 * `var a = factory.v({domain: [1, 2, 3])`,
 * `var a = factory.v({domain: ["blue", "yellow", "red"])`.

## save(), load() and pop()
The method save will save all factory variable current state, load will restore all variables to 
last saved state. pop() will free variable saved state but will not restore it.
* Usage:
 * `factory.save()`, save all, created with factory, variables current state.
 * `factory.load()`, restore variables with last saved state.
 * `factory.pop()`, free variable saved state but don't restore it.

## getVars()
Returns a Array with all factory variables.
* Usage
 * `factory.getVars()`

# Variable Methods

After creating the factory,
<pre>
var Variables = require('lib/variable');
var factory = new Variables();
</pre>

You can create variables objects like this:
<pre>
var myvar = factory.v();
</pre>

You can create as many variables as you like, factory will keep track of create variables. 
This section describes the variable Methods.

## getValue()
Returns variable value or undefined if variable has no value.
* Usage:
 * `a.getValue()`

## getValues()
Returns a array of variable possible values or [] if none.
* Usage:
 * `a.getValues()`

## unify(v)
Unify a variable with other variable (v). Similar to equal operation.

* Returns:
 * true: if both variables are successfully unified (they must respect constrains),
 * false: variables are not unifiable because at least one of them break the constrains. 
* Usage:
 * `a.unify(b)`

## notUnify(v)
Not Unify a variable with other variable (v). Similar to not equal operation.

* Returns:
 * true: if both variables are successfully not unified (they must respect constrains),
 * false: variables are not (not) unifiable because at least one of them break the constrains. 
* Usage:
 * `a.notUnify(b)`

## setValue(value)
Set the variable value.
* Returns:
 * true: value is successfully set (value must respect constrains).
 * false: value cant be set because is conflicting with at least one constrain.
* Usage:
 * `a.setValue("blue")`

## setNoValue(value)
Restrict variable to not be equal to value.

* Returns:
 * true: value is successfully taken from variable possible values (value must respect constrains).
 * false: variable is already set with this value, so it cant be different from this value.
* Usage:
 * `a.setNoValue("blue")`

# Events
## onvalue(fn)
* Params:
 * fn: function(variable,value) to be called when variable value is set.
* Usage:
 * `a.onvalue(function (a, value) {console.log("a = " + value + "=" + a.getValue())})`

## ondomain(fn)
* Params:
 * fn: function(variable,values) to be called when domain changes. It also fires when variable value is set.
* Usage:
 * `a.ondomain(function (a, values) {console.log("a = " + values + "=" + a.getValues())})`



