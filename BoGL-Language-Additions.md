1. Tuple patterns in let expressions such as

       let (x,y,z) = e in e


2. Predefined higher-order board functions to provide control structures for dealing with boards without introducing higher-order functions into BoGL in general. For example:

        all : (Content -> Bool, Board) -> Bool
        any : (Content -> Bool, Board) -> Bool
        map : (Content -> Content, Board) -> Board

3. Tuple projection to generalize and obviate tuple selectors such as fst, snd, fstOf3, etc. We can use syntax and semantics such as:

        #i(e1,...,ek) --> ei
    and

        #(i1,...il)(e1,...,ek) --> (e{i1},...,e{il})

4. Language levels, or server settings, such that we can control what language features are accessible.