* ~How do we handle the `while false` case?~
* Don't we need to specify row/column for the input function? 
* is our Types datatype valid? Can it be simplified in any way without allowing invalid types?
* do we want this syntax? `initialBoard(positions) = Empty`
  * doesn't it teach a bad concept? should we have some built in map functions?
* if we enforce type signatures, does the type checker not need to infer types? 
  * the user is interacting with their programs through a repl, so we need to infer types there? or do they provide type signatures in the repl as well?
* What's the correct way to do reading an entire file in like this (the issue I have is with function values that require applying functions not yet in the environment because they are defined further down)? I have call-by-name semantics currently because it made that easier, do we want call-by-value?
* Are the types Int | Symbol and Symbol | Int equivalent? What about Int | Symbol1 | Symbol2 and Int | Symbol2 | Symbol1?
* Instead of getting IO in our programs, implementation idea: "stateless" gameplay, save the list of all moves up to the point, when a new move is input, rerun the game with all the moves.(This is the way RTSes and most FPSes based on the quake engine do game recordings)
* BSD or GPL for the license?
* What's the preference on separating into web front-end, haskell back-end? or should it absolutely be packaged as one program, for ease of installation? 
* 