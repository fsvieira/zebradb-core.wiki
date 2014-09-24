# zebrajs

zebrajs is a constrain problem solving lib made in JavaScript. The goal of the lib is to provide tools to solve constrain problems like sudoku, zebra (aka Einstein puzzle) or any other problem defined with constrains.

The zebrajs variables are defined in a way that they dont depend on any search algorithm letting users to define their own methods: such as deep search, backtracking, genetic search...

The core of zebra lib are the variables.

[Variable API](api) 


# Variables API

* [Static Functions](#static-functions)
 * [v()](#voptions)
 * [saveAndLoad()](#saveandloadvars)

* [Variable Methods](#variable-methods)
 * [getValue()](#getvalue)
 * [getValues()](#getvalues)
 * [unify()](#unifyv)
 * [notUnify()](#notunifyv)
 * [setValue()](#setvaluevalue)
 * [setNoValue()](#setnovaluevalue)
 * [tryValues()](#tryvaluessl)

* [Events](#events)
 * [onvalue()](#onvaluefn)
 * [ondomain()](#ondomainfn)

# Static Functions
## v(options)

Creates a new variable, same as `new Variable(options)`

* Options 
 * domain: array of possible values for the variable. If as only one value then it will be also the variable value.

* Usage: 
 * `var a = Variable.v()`
 * `var a = Variable.v({domain: ["blue"])`, variable has "blue" value and domain ["blue"],
 * `var a = Variable.v({domain: [1, 2, 3])`,
 * `var a = Variable.v({domain: ["blue", "yellow", "red"])`.

# Varible Methods
## saveAndLoad(vars)

Returns an object to save and load variables state.
* vars: array of variables to save/load,
* returns an object with a save and load method.
* Usage:
 * `var sl = Variable.saveAndLoad([a, b, c]);`
 * `sl.save()` save variable a, b, c state,
 * `sl.load()` restore saved state of variables a, b, c.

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

## tryValues(sl)
TryValues function is a brute force function that will try all possible variable values and check if other constrained variables hold (if they are guaranteed to have a value).
This function is meant to reduce the domain (possible) values.

* Params:
 * sl: an object with save and load methods, to save and load variables. (See [saveAndLoad()](#saveandloadvars))
* Usage:
 * `a.tryValues()`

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



