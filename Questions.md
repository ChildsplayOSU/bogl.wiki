* ~How do we handle the `while false` case?~
* Don't we need to specify row/column for the input function? 
* is our Types datatype valid? Can it be simplified in any way without allowing invalid types?
* do we want this syntax? `initialBoard(positions) = Empty`
  * doesn't it teach a bad concept? should we have some built in map functions?
* if we enforce type signatures, does the type checker not need to infer types? 
  ~* the user is interacting with their programs through a repl, so we need to infer types there? or do they provide type signatures in the repl as well?~ think I solved
* What's the correct way to do reading an entire file in like this (the issue I have is with function values that require applying functions not yet in the environment because they are defined further down)? Is forcing students to deal with dependencies something we should do? I have call-by-name semantics currently because it made that easier (but it's very messy and I'm not pleased with it), do we want call-by-value?
* Are the types Int | Symbol and Symbol | Int equivalent (note: according to the syntax Symbol | Int shouldn't be possible I think)? What about Int | Symbol1 | Symbol2 and Int | Symbol2 | Symbol1? Also, I am correct in thinking that the only source of extended types is the `if then else` construct?
* More on Symbols: Should the syntax of Xtype be (Type | Symbol*) instead of (Type | Name)? Also is each symbol it's own type, or do they all live in the same Symbol type?
* Instead of getting IO in our programs, implementation idea: "stateless" gameplay, save the list of all moves up to the point, when a new move is input, rerun the game with all the moves.(This is the way RTSes and most FPSes based on the quake engine do game recordings). This means that the students are, unknowingly, writing an "interpreter" for sequences of moves that outputs a board state, but to them it looks like its running interactively and asking for input.
* App is `App Name Expr` or `App Expr Expr` where the first `Expr` is a Ref to the function? 
* BSD or GPL for the license?
* What's the preference on separating into web front-end, haskell back-end? or should it absolutely be packaged as one program, for ease of installation/maintenance? 
* From a maintenance standpoint, is there an issue with using monad transformer stacks? they certainly make the code a little harder to reason about immediately
