# Sudoku Solver

In this tutorial we will write a solver for sudoku puzzles (9x9 grid).

(** You can find the code here https://github.com/fsvieira/zebrajs/blob/master/examples/sudoku/solver.js **)

First lets include variable lib and setup a test puzzle:
<pre>
var Variable = require("../../lib/variable");

var puzzle = [
	0, 0, 0,  7, 0, 0,  0, 0, 0,
	1, 0, 0,  0, 0, 0,  0, 0, 0,
	0, 0, 0,  4, 3, 0,  2, 0, 0,
	
	0, 0, 0,  0, 0, 0,  0, 0, 6,
	0, 0, 0,  5, 0, 9,  0, 0, 0,
	0, 0, 0,  0, 0, 0,  4, 1, 8,
	
	0, 0, 0,  0, 8, 1,  0, 0, 0,
	0, 0, 2,  0, 0, 0,  0, 5, 0,
	0, 4, 0,  0, 0, 0,  3, 0, 0,
];
</pre>
I have choose 0 to be the unknown value in our puzzle.

Before starting to create variables we need to create a variable factory, like this:
<pre>
var factory = new Variable();
</pre>

Now lets create the variables for this puzzle:
<pre>
function setupPuzzle (puzzle) {
	var v = factory.v;
	
	// create variables,
	var solution = [];
	puzzle.forEach (function (value) {
		solution.push(v(value?{domain: [value]}:{domain: [1, 2, 3, 4, 5, 6, 7, 8, 9]}));
	});

       return solution;
}

var solution = setupPuzzle(puzzle);
</pre>
 
The function will create all variables for the puzzles. If a value is defined than the variable is initialized with that value, if not variable is initialized with domain=[1, 2, 3, 4, 5, 6, 7, 8, 9];

To better see what is happening lets define print function:
<pre>
function print(solution) {
	var s = "";
	for (var i=0; i!==9*9; i++) {
		s +="[" + solution[i].getValues() + "]" + (((i+1)%9)?" ":"\n");
	}
	console.log(s);
}

print(solution);
</pre>

The output is not very pretty, especially because we didn't add any constrains yet we have a lot of possible values for each variable.
* Output:
<pre>
[1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [7] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9]
[1] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9]
[1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [4] [3] [1,2,3,4,5,6,7,8,9] [2] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9]
[1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [6]
[1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [5] [1,2,3,4,5,6,7,8,9] [9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9]
[1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [4] [1] [8]
[1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [8] [1] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9]
[1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [2] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [5] [1,2,3,4,5,6,7,8,9]
[1,2,3,4,5,6,7,8,9] [4] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9] [3] [1,2,3,4,5,6,7,8,9] [1,2,3,4,5,6,7,8,9]
</pre>

We need to add sudoku constrains too the variables, sudoku constrains are:

* lines: distinct values for lines,
* rows: distinct values for rows,
* squares: distinct values for squares (3x3).

So to do this I will change setupPuzzle function to group this values as lines, rows and squares like this:
<pre>
function setupPuzzle (puzzle) {
	var v = factory.v;
	
	// create variables,
	var solution = {
		rows: {},
		cols: {},
		squares: {},
		all: [],
	};
	
	puzzle.forEach (function (value, index) {
		var p = v(value?{domain: [value]}:{domain: [1, 2, 3, 4, 5, 6, 7, 8, 9]});
		var y = Math.floor(index/9);
		var x = index - y*9;
		var squareOffset = Math.floor(x/3) + Math.floor(y/3)*3 ;
		
		solution.all.push(p);
		(solution.rows[y] = (solution.rows[y] || [])).push(p);
		(solution.cols[x] = (solution.cols[x] || [])).push(p);
		(solution.squares[squareOffset] = (solution.squares[squareOffset] || [])).push(p);
		
	});

	return solution.all;
}
</pre>

Now with all variables in the corresponding groups we write the code to make variables distinct (we will use notUnify to do this):

<pre>
function distinct (groups) {
	for (var g in groups) {
		var vars = groups[g];

		// mk all vars in this group distinct,
		for (var i=0; i!==vars.length; i++) {
			var a = vars[i];
			for (var j=i+1; j!==vars.length; j++) {
				var b = vars[j];
				a.notUnify(b);
			}
		}
	}
}
	
distinct(solution.rows);
distinct(solution.cols);
distinct(solution.squares);
</pre>

After applying constrains we will have less possible values when we print the solution:
<pre>
[2,3,4,5,6,8,9] [2,3,5,6,8,9] [3,4,5,6,8,9] [7] [1,2,5,6,9] [2,5,6,8] [1,5,6,8,9] [3,4,6,8,9] [1,3,4,5,9]
[1] [2,3,5,6,7,8,9] [3,4,5,6,7,8,9] [2,6,8,9] [2,5,6,9] [2,5,6,8] [5,6,8,9] [3,4,6,7,8,9] [3,4,5,7,9]
[5,6,7,8,9] [5,6,7,8,9] [5,6,7,8,9] [4] [3] [5,6,8] [2] [6,7,8,9] [1,5,7,9]
[2,3,4,5,7,8,9] [1,2,3,5,7,8,9] [1,3,4,5,7,8,9] [1,2,3,8] [1,2,4,7] [2,3,4,7,8] [5,9] [2,3,9] [6]
[2,3,4,6,8] [1,2,3,6,8] [1,3,4,6,8] [5] [1,2,4,6] [9] [7] [2,3] [2,3]
[2,3,5,6,7,9] [2,3,5,6,7,9] [3,5,6,7,9] [2,3,6] [2,6,7] [2,3,6,7] [4] [1] [8]
[3,5,6,7,9] [3,5,6,7,9] [3,5,6,7,9] [2,3,6,9] [8] [1] [6,9] [2,4,6,7,9] [2,4,7,9]
[3,6,7,8,9] [1,3,6,7,8,9] [2] [3,6,9] [4,6,7,9] [3,4,6,7] [1,6,8,9] [5] [1,4,7,9]
[5,6,7,8,9] [4] [1,5,6,7,8,9] [2,6,9] [2,5,6,7,9] [2,5,6,7] [3] [2,6,7,8,9] [1,2,7,9]
</pre>

The last thing to do is to solve the puzzle, for that I am going to use backtrack search algorithm.
Backtrack is alredy implemented so the only thing we need is to import it and use it.
<pre>
var backtrack = require("lib/backtrack");
backtrack(factory, print);
</pre>

Backtrack will try all variables values (defined on factory). If it finds a solution it will call print function with all factory variables. 
In this example the output would be: 
<pre>
[2] [6] [4] [7] [1] [5] [8] [3] [9]
[1] [3] [7] [8] [9] [2] [6] [4] [5]
[5] [9] [8] [4] [3] [6] [2] [7] [1]
[4] [2] [3] [1] [7] [8] [5] [9] [6]
[8] [1] [6] [5] [4] [9] [7] [2] [3]
[7] [5] [9] [6] [2] [3] [4] [1] [8]
[3] [7] [5] [2] [8] [1] [9] [6] [4]
[9] [8] [2] [3] [6] [4] [1] [5] [7]
[6] [4] [1] [9] [5] [7] [3] [8] [2]
</pre>

And we have solved the puzzle ;)

Backtrack algorithm is not complicated, so lets see what is going on.
The code for backtrack is this:
<pre>
function backtrack(f, r, callback) {
	if (r.length === 0) {
		callback(f.getVars());
	}
	else {
		r.sort(function (a, b) {
			return b.getValues().length < a.getValues().length;
		});
		
		var a = r[0];
		if (a.getValues().length > 0) {
			a.getValues().forEach (function (value) {
				f.save();
				if (a.setValue(value)) {
					backtrack(f, r.slice(1), callback);
				}
				f.load();
			});
		}
	}
}

module.exports = function (factory, callback) {
	backtrack(factory, factory.getVars(), callback);
};
</pre>

* Init
 * backtrack is initialized with all variables,
* Backtrack is defined as a recursive function, our stop conditions are:
 * success: all variables have one value, there is nothing more to test, a solution was found
<pre>
if (r.length === 0) {
	callback(f.getVars());
}
</pre>
 * fail: set value to variable fails, try next value:
<pre>
if (a.setValue(value)) { // if fails backtrack is not called on remaining variables.
  backtrack(f, r.slice(1), callback);
}
</pre>
* Every time a value is successfully set on a variable backtrack is called with the remaining variables:
<pre>
backtrack(f, r.slice(1), callback); // r.slice(1), call backtrack with copy of r without first element.
</pre>
* To save and restore the state function executes save before changing the variable and load() to restore the state. Notice that if backtrack is called it will only restore the state after the function returns.

Thats it, happy puzzling :D

