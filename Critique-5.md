Critique by: Renata

We both agreed that we need to write error messages for our DSLs.
Bridge DSL is that it allows users a lot of freedom;
which is great since it's a language for annotation and people have their own annotation style.
Though this makes it harder to catch errors, since there are a lot of different ways a users' output may not be what they expect.
I think letting the users' have a lot of freedom is more of a priority than restricting input so that errors are easier to catch though.

For the delimiter of the next annotation, I don't think newlines is a bad way to denote the end of an annotation.
One drawback is that users cannot write multi-line annotations, but the annotations are usually short.
One possible solution is to use * as bullet points, which mirrors how annotations are denoted in the auction input.
```
* First annotation.
* Second annotation.
```
This would also eliminate the small inconsistency of enforcing newlines only for annotations.
I also doubt that * is typically used in annotations.