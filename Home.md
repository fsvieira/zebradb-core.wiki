# zebrajs

zebrajs is a constrain problem solving lib made in JavaScript. The goal of the lib is to provide tools to solve constrain problems like sudoku, zebra (aka Einstein puzzle) or any other problem defined with constrains.

The zebrajs variables are defined in a way that they dont depend on any search algorithm letting users to define their own methods: such as deep search, backtracking, genetic search...

The core of zebra lib are the variables, 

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

* Options 
 * domain: array of possible values for the variable.
* Usage: 
 * `var a = Variable.v()`
 * `var a = Variable.v({domain: [1, 2, 3])`
 * `var a = Variable.v({domain: ["blue", "yellow", "red"])`

# Varible Methods
## saveAndLoad(vars)
## getValue()
## getValues()
## unify(v)
## notUnify(v)
## setValue(value)
## setNoValue(value)
## tryValues(sl)

# Events
## onvalue(fn)
## ondomain(fn)


