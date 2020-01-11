* ~How do we handle the `while false` case?~
* <b>Don't we need to specify row/column for the input function?</b>
    * Ans: If it's one input (Int), only columns.
* ~<b>is our Types datatype valid? Can it be simplified in any way without allowing invalid types?</b>~
* <b>do we want this syntax? `initialBoard(positions) = Empty`</b>
  * doesn't it teach a bad concept? should we have some built in map functions?
    * Follow up: Are there built-in functions that grab board regions?
* <b>if we enforce type signatures, does the type checker not need to infer types?</b>
  ~* the user is interacting with their programs through a repl, so we need to infer types there? or do they provide type signatures in the repl as well?~ think I solved
    * Ans: Don't worry about type inference. 
* <b>What's the correct way to do reading an entire file in like this (the issue I have is with function values that require applying functions not yet in the environment because they are defined further down)? Is forcing students to deal with dependencies something we should do? I have call-by-name semantics currently because it made that easier (but it's very messy and I'm not pleased with it), do we want call-by-value?</b>
    * Ans: Do not deal with dependencies (not by ordering). Call by value. 
* <b>Are the types Int | Symbol and Symbol | Int equivalent (note: according to the syntax Symbol | Int shouldn't be possible I think)? What about Int | Symbol1 | Symbol2 and Int | Symbol2 | Symbol1? Also, I am correct in thinking that the only source of extended types is the `if then else` construct?</b>
    * Ans: Treat as set. Int == (Int | Int), etc.
* More on Symbols: Should the syntax of Xtype be (Type | Symbol*) instead of (Type | Name)? Also is each symbol it's own type, or do they all live in the same Symbol type?
    * Ans: No. This syntax defines a very simple form of dependent types (in the sense of types extended by values). Each name can be used as a constructor when its defined as an extension to a particular type. For example, the type `Player|Empty` contains the values of type `Player` plus the value `Empty`. The type of `Empty` is `Symbol` or `T|Empty` for any type `T`.
* Instead of getting IO in our programs, implementation idea: "stateless" gameplay, save the list of all moves up to the point, when a new move is input, rerun the game with all the moves.(This is the way RTSes and most FPSes based on the quake engine do game recordings). This means that the students are, unknowingly, writing an "interpreter" for sequences of moves that outputs a board state, but to them it looks like its running interactively and asking for input.
* App is `App Name Expr` or `App Expr Expr` where the first `Expr` is a Ref to the function? 
    * Ans: It should be the former (but only function names, and not constructor names are allowed. Also, a function is applied to a list of arguments.
* BSD or GPL for the license?
    * Ans: What are the implications?
* What's the preference on separating into web front-end, haskell back-end? or should it absolutely be packaged as one program, for ease of installation/maintenance?
    * Ans: TBD. 
* From a maintenance standpoint, is there an issue with using monad transformer stacks? they certainly make the code a little harder to reason about immediately
    * Ans: TBD.
