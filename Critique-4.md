Critique by: Renata

For annotating the auction, we found that there are unicode superscript characters. 
So maybe the user can put in asterisks next to an annotation-worthy bid, then the program could replace the asterisks with enumeration.
The user should definitely not be required to enter a unicode superscript number, since this would be a major hassle.
Maybe they can write in a number in square brackets which the program replaces with a superscript.

Alternatively, it would be nice if the input format for the auction is the same and the user does not need to specify annotation numbers for each bid they want to annotate.
This would help if they've numbered a bid as annotation 1, but then realized that a bid before that should also be annotated.
This way they would not need to reindex their annotations.
Maybe instead, the user could enter annotations associated with a particular bid, say 1NT, and associate the annotation with a bid.
Then the program can figure out where to put the subscripted number.
This way the method of entering bids could be the same, but the user can specify an additional sequence of strings, say
```
"1H: Renata miscounted points and bid too ambitiously, it should have been 2H"
```
then the program reads the `1H` part and puts an appropriate subscript at `1H` in the displayed auction.

Since there are 4 options for vulnerabilities (5 if you count the unspecified vulnerability), I think case classes, as opposed to strings, could be a nice way to input vulnerability into the display auction function.
You could have an abstract `Vulnerability` class which is extended into `NoneVul` and the other 3 case classes.
This way, a user using an IDE, could get suggestions for the input to the display auction function.
This would also save the user the minor trouble of entering quotation marks, the type restriction could also help inform users about what argument is expected.