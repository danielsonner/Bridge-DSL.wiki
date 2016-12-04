# Design notebook entry

## Last week's critique

One of the bigger design choices this week was deciding how to add annotations for artificial bids. [Last week's critique](https://github.com/danielsonner/Bridge-DSL/wiki/Critique-4) offered a couple of great suggestions. Liked the suggested syntax which was
```
"1H: Renata miscounted points and bid too ambitiously, it should have been 2H"
```
however some calls such as double (x) and redouble (xx) can be repeated in an auctions so I think doing this would create some ambiguity with the suggested syntax. I agree with the idea that the user shouldn't have to renumber all the bids on their own if they forgot to put in one, so I decided to use the syntax of adding an * to the artificial bid in the auction and then adding the description in an annotations object where different annotations are separated by spaces. See the [scientific auction](https://github.com/danielsonner/Bridge-DSL/blob/master/internal/src/Program.scala) for how this syntax works. The scientific auction looks like this:
```
 W   N   E   S
 -   P   2♦¹ P  
2NT² P   3♥³ P  
4NT⁴ P   5♥⁵ P  
 6♣⁶ P   6♠⁷ P  
 7♠  P   P   P  

1. Precision: 10-15 HCP; 4414, 4405, or (43)15 shape
2. Asking
3. 4=3=1=5, non-minimum
4. RKC for spades
5. 2 keycards without the spade Q
6. Club suit ask
7. AK or KQ in clubs
```

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
