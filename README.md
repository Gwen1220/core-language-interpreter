# CORE Language Interpreter

An interpreter for **CORE**, a small imperative teaching language, written in plain Java with no external dependencies. It was built in five stages for a programming languages course (CSE 3341), growing from a lexical scanner into a full interpreter with procedures, a call stack, and reference-counting garbage collection.

```
source.code ──> CoreScanner ──> Parser ──> parse tree ──> execute ──> output
                 (tokens)    (recursive       ▲
                              descent)    input.data
```

## Project stages

Each folder is a self-contained snapshot, and each stage builds on the one before it. **`Proj5` is the most complete version.**

| Folder | Stage | What it adds | Program output |
| --- | --- | --- | --- |
| [`Proj1`](Proj1) | Scanner | Keywords, symbols, identifiers, constants, strings | The token stream |
| [`Proj2`](Proj2) | Parser | Recursive-descent parser, parse tree, semantic checks | The program, pretty-printed |
| [`Proj3`](Proj3) | Interpreter | Execution, nested scopes, objects, input from a data file | Printed values |
| [`Proj4`](Proj4) | Procedures | Procedure declarations, calls, recursion | Printed values |
| [`Proj5`](Proj5) | Garbage collection | Reference counting for objects | Printed values and `gc:n` lines |

## Quick start

You need a JDK (checked with OpenJDK 21).

```bash
git clone https://github.com/Gwen1220/core-language-interpreter.git
cd core-language-interpreter/Proj5/src
javac Main.java
java Main Correct/5.code Correct/5.data
```

The arguments differ by stage:

| Stage | Run from | Command |
| --- | --- | --- |
| Proj1 | `Proj1` | `javac *.java && java Main <file.code>` |
| Proj2 | `Proj2/src` | `javac Main.java && java Main <file.code>` |
| Proj3, Proj4, Proj5 | `Proj3/src`, `Proj4/src`, `Proj5/src` | `javac Main.java && java Main <file.code> <file.data>` |

The `.data` file holds whitespace-separated integers, which `read` consumes in order.

## Example

`demo.code` adds up the numbers from `n` down to 1:

```
procedure demo is
	integer n;
	object total;
	procedure addTo(object acc, item) is
		acc['sum'] = acc['sum'] + item;
	end
begin
	total = new object('sum', 0);
	read(n);
	for (n = n; 0 < n; n - 1) do
		object x;
		x = new object('default', n);
		begin addTo(total, x);
	end
	print(total['sum']);
end
```

With `3` in `demo.data`, Proj5 prints:

```
gc:1
gc:2
gc:1
gc:2
gc:1
gc:2
gc:1
6
gc:0
```

`gc:n` is the number of live objects, printed whenever it changes. Here `total` stays alive throughout, while each `x` is collected at the end of its loop iteration.

## The language

- **Integers** are declared with `integer x;`. Constants range from 0 to 8191.
- **Objects** are declared with `object o;` and map string keys to integers.
  - `o = new object('key', 1);` creates an object with one entry.
  - `o['key'] = 2;` sets an entry, and `o['key']` reads one.
  - `a : b;` makes `a` refer to the same object as `b`.
  - A bare `o` in an expression or assignment means `o['default']`.
- **Control flow** is `if ... then ... else ... end` and `for (i = 0; i < n; i + 1) do ... end`. The third part of `for` is the loop variable's next value.
- **Conditions** use `==`, `<`, `not`, `and`, `or`, with `[ ]` for grouping.
- **Input and output** are `read(x);` and `print(expr);`.
- **Procedures** take one or more object parameters and are called with `begin name(a, b);`. Arguments are passed by sharing: a procedure can modify the caller's object, but rebinding a parameter does not affect the caller.

<details>
<summary>Full grammar (as parsed in Proj5)</summary>

```
<procedure>  ::= procedure ID is [ <decl-seq> ] begin <stmt-seq> end
<decl-seq>   ::= ( <decl> | <function> ) [ <decl-seq> ]
<decl>       ::= integer ID ; | object ID ;
<function>   ::= procedure ID ( object <parameters> ) is <stmt-seq> end
<parameters> ::= ID [ , <parameters> ]
<stmt-seq>   ::= <stmt> [ <stmt-seq> ]
<stmt>       ::= <assign> | <if> | <loop> | <print> | <read> | <decl> | <call>
<call>       ::= begin ID ( <parameters> ) ;
<assign>     ::= ID = <expr> ;
               | ID '[' STRING ']' = <expr> ;
               | ID = new object ( STRING , <expr> ) ;
               | ID : ID ;
<if>         ::= if <cond> then <stmt-seq> [ else <stmt-seq> ] end
<loop>       ::= for ( ID = <expr> ; <cond> ; <expr> ) do <stmt-seq> end
<print>      ::= print ( <expr> ) ;
<read>       ::= read ( ID ) ;
<cond>       ::= <cmpr> [ ( and | or ) <cond> ] | not <cond> | '[' <cond> ']'
<cmpr>       ::= <expr> ( == | < ) <expr>
<expr>       ::= <term> [ ( + | - ) <expr> ]
<term>       ::= <factor> { ( * | / ) <factor> }
<factor>     ::= ID [ '[' STRING ']' ] | CONST | ( <expr> )
```

Here `[ ]` marks an optional part and `{ }` a repeated one. Quoted brackets are literal.

</details>

## How it works

The source for Proj2 through Proj5 is under `src/`:

| Path | Role |
| --- | --- |
| `Main.java` | Entry point; connects the scanner, parser, and execution |
| `project2/CoreScanner.java`, `Core.java` | Scanner and token types |
| `project2/Parser/Parser.java` | Recursive-descent parser with one method per grammar rule |
| `project2/Node/*Node.java` | Parse tree nodes; each can print itself and, from Proj3 on, execute or evaluate itself |
| `project2/SemanticChecker.java` | Undeclared, duplicate, and mistyped variables (used in Proj2 and Proj3) |
| `project2/Node/VariableTable.java` | Stack of scopes holding variables, plus the input data (Proj3 on) |
| `project2/Node/FunctionMap.java`, `CallNode.java` | Procedure lookup and calls (Proj4 on) |
| `project2/Node/GcManeger.java` | Live object count and `gc:n` output (Proj5) |

In Proj5, the variable table checks whether an object is still referenced when a scope ends or a variable is re-pointed with `:`. If no reference remains, the live count drops. Anything still alive when the program finishes is released then.

## Tests

Each stage has sample programs in `Correct/`, and Proj1 through Proj4 also have invalid programs in `Error/`. Run a stage's tests from the folder that holds its `tester.sh` (`Proj1`, or `src` for the others):

```bash
cd Proj5/src
bash tester.sh
```

| Stage | Valid programs passing | Invalid programs |
| --- | --- | --- |
| Proj1 | 13 / 13 | 4 |
| Proj2 | 26 / 26 | 10 |
| Proj3 | 30 / 30 | 4 |
| Proj4 | 10 / 10 | 4 |
| Proj5 | 10 / 10 | none |

For invalid programs, the script shows the error message and asks you to confirm that it fits. The scripts for Proj2 through Proj5 use the `timeout` command, which macOS does not include by default; install it with `brew install coreutils` or remove `timeout 5` from the script. Running the tests rewrites the `.student` output files.

## Known limitations

- `+`, `-`, `*`, and `/` group from the right, following the recursive grammar, so `8 - 3 - 2` is 7. Use parentheses to group from the left.
- There are no negative constants; write `0 - 5` instead.
- Proj4 and Proj5 skip the semantic checker, so mistakes such as undeclared variables are reported only when that line runs.
- In Proj5, assigning `new object(...)` to a variable that already holds an object does not lower the live count until the program ends.
- From Proj2 on, a string with no closing quote makes the scanner hang instead of reporting an error.
