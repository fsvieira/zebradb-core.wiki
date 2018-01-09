# Language

Zebrajs language consists of two parts the definitions and the query, both parts share the same language of zebra-system terms, which is defined by
a certain formal syntax, and a set of transformation rules.

The zebra language is very simple, it only has constants, variables, tuples and negation.

A math function can be represented as a set of tuples, so on zebra language you can think of tuples has functions, 
for example, the binary function and:
  * &: bin -> bin -> bin
 
Where operatar & can be defined as a table:
 * p q | p & q
 * 0 0 | 0
 * 0 1 | 0
 * 1 0 | 0 
 * 1 1 | 1

On zebra language we define such function like this:
 * (0 & 0 = 0)
 * (0 & 1 = 0)
 * (1 & 0 = 0)
 * (1 & 1 = 1)

The 0, 1, & and = are just simbols (constants) and have no meaning to zebra-system, when we perform 
the query:
 * ?('p & 'q = 'r)

zebra-system is going to match query with all definitons and will unify variables 'p, 'q and 'r with the 
values found, on this example we will get the all & table.

So if we do another query like this:
 * ?('p & 'q = 1) we will get (1 & 1 = 1).

All symbol can be variables, lets define another function:
 * (0 | 0 = 0)
 * (0 | 1 = 1)
 * (1 | 0 = 1)
 * (1 | 1 = 1)

Now we ask the system what operations would give us the result of 1: ?('p 'o 'q = 1), and 
the result would be:
 * (1 & 1 = 1)
 * (0 | 1 = 1)
 * (1 | 0 = 1)
 * (1 | 1 = 1)

Now lets make a query with a negation:

* ?('p | 'q = 1 ^('p & 'q = 1))

On this query the negation is ^('p & 'q = 1), all negations starts with ^, they always negate a tuple, and
they are hidden witch means they are considered for unification.

So the result of this query would be:
 * (0 | 1 = 1 ^(1 & 0 = 1)) => (0 | 1 = 1)
 * (1 | 0 = 1 ^(0 & 1 = 1)) => (1 | 0 = 1)

So we are excluding (1 | 1 = 1) because ^(1 & 1 = 1) exists, witch means negation doesn't fail and so it can't be true.

# Transformation Language
 The transformation language purpose is to transform zebrajs query results into Json, strings or numbers.
 
 While the definitions/query language uses the unification the transformation language uses pattern matching and is guaranteed to terminate.

 Both languages can be used together no special separation needed, and the syntax is at follows:

## Function declaration:
  funcname:
    patternMatch -> Value,
    ....
    patternMatch -> Value.

Functions statements are separated by , and terminated by .

## Function query output transformation
  To send the output of a query to be transformed just add "| funcname" after the query, like this:

  Ex.
   (nat 0)
   ?(nat 'v) | funcname

### Pattern match,

 The only valid values for pattern matching are tuples, constants or '.
 The special pattern ' can only appear as final statement and its used as the default match.

 Pattern matching starts from the top until it finds a match, or if doesn't find any it will return a default value. Once a match is found the value of the match is returned.

### Value 
 The returning value can be JSON, String, math expressions or just a number.
 
 In a value statement there can be function calls like this: <variable> | funcname

 Function calls can only operate on variables, variables are defined on the pattern match tuple.
 Ex.
```
  example1:
     ' -> "do it".

  example:
    (tuple 'var) -> 'var | example.
```
 All variables must be declared on tuple, or an error will occur.
 
### JSON examples:

```
(yellow)

color: ('v) -> {color: "'" 'v "'"}.

?(yellow) | color
```
Output: {color: 'yellow'}

```
(nat 0)
(nat (nat 'x))

json:
   (nat 0) -> {nat: 0},
   (nat 'x) -> {nat: 'x | json} 

?(nat (nat 0)) | json
```
Output: {nat: {nat: 0}}

### String examples

A string value must always start with a strings, strings can be concatenated with values and other strings.
```
(char ' (char))
(char ' (char ' '))

(char (char 'x))

string:
  (char 'l (char)) -> "" l,
  (char 'a (char 'b 's)) -> "" 'a "" 'b "" 's | string.

?(char l (char e (char o (char))) | string
```
Output: leo

### Math expression

```
(nat 0)
(nat (nat 'x))

toDecimal: 
  (nat 0) -> 0,
  (nat (nat 'n)) -> 'n | toDecimal + 1.

?(nat (nat (nat 0))) | toDecimal 
```
Output: 2




 


