* Where we currently are:
    * We have the frontend working with the backend, but we need to fix some changes with inputs vs commands
    * We are working on a package
    * We also have a means of [installing from scratch](https://github.com/The-Code-In-Sheep-s-Clothing/Spiel-Lang#installation) for Spiel-Lang
    * The [frontend/GUI](https://github.com/The-Code-In-Sheep-s-Clothing/Spiel-Front#installation) has a means of installing everything besides Node itself so far.
        * ```npm run setup``` and ```npm run startProduction```
    * We each have Linux/Mac/Windows systems, so we know it works across platforms. We just need to introduce installation packages/scripts for each.

* Can we remove the built in (or predefined) next function? It requires knowing how the user defines their players or possibly updating the syntax again to have Players be a required type like Board and Input. I think we are all hoping to have a final, stable syntax so the second option is undesirable. It is also easy for a user to define next with if expressions. 

**Yes.** (Good point; thanks for pointing this out!)  I think we should not have any predefined functions that depend on user definitions, but we cannot completely avoid this, since the type of the function `input' depends on the type definition of the type `Input', which is provided by the user.

* Can we have an official, updated list of functions which should be supplied by us? And, a division of which ones should be provided in BoGL itself (so users can see how more advanced functions are written) and which ones we may define internally with Haskell.  

OK. I will update the syntax definition accordingly and let you know.

