# Design notebook entry

## Last week's critique

One of the bigger design choices this week was deciding how to add annotations for artificial bids. [Last week's critique](https://github.com/danielsonner/Bridge-DSL/wiki/Critique-4) offered a couple of great suggestions. I liked the suggested syntax which was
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

I appreciate the idea about using case classes for the various vulnerabilities. I did not get to it yet, but I do plan to add it at some point in the future, although I think an enum might be more appropriate than case classes.

## Description

This week I mostly went through and added features that I enumerated last week. The features I added were:
* Improve Hiding Certain Hands
* Annotations for bidding
* Display a play diagram
* Autocapitalize KQJTA
* Autocapitalize bids (ie nt => NT)

Improving the display when hands are hidden I think is a very nice addition to the language since I think this could be a heavily utilized feature. Additionally annotations for the bidding is a very important feature since artificial bids are not uncommon in bridge, as as you can see in the scientific auction above (which is a real auction played in a large tournament by world class players), knowing the meaning is critical in some cases. I think the language is made more powerful by its ability to show a play diagram. I think this will be a somewhat rarely used feature, since it is often easier to say in plain english what happened than give the trick by trick play. However, it is nice to have the capability since for some hands it is very important to see just about every card. The autocapitalization is a nice feature so that a users laziness (failure to capitalize things when writing a program) in inputting hands will not result in a worse output.

Adding these features required me to sacrifice one of my design goals of not requiring explicit types by the users. I am ok with this compromise because while it is necessary now to explicitly name certain types it is only necessary to do so when using more advanced features of the language. For the simplest things such as displaying a hand and an auction, it is still the case that no explicit type naming is required. Moreover, I think the alternatives to requiring explicit types for the advanced features are messier than requiring explicit types (for instance I could change the name of the display function to displayPlayDiagram instead of display but this seems worse than explicit usage of types).

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

The most pressing things to do are a full code review where I clean up code and write comments, improve the error messages,  write a few more sample programs and write up documentation on how to use the language.

**What questions do you have for your critique partners? How can they best help
you?**

How does the final choice I made for annotating auctions seem to you? Do you have a better idea than using a newline to delimitate the next annotation? For most of the language newlines do not matter, but for inputting the annotations I couldn't think of a better delimitator so I used a newline. Does it feel inconsistent that newline matters for this and nothing else or is it clear enough that newline must be the delimitator for the annotations? Do you agree that it is ok to use explicit types for certain features of the language or think there is a better solution?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

Hmmm I really wasn't paying attention to time spent on project this week. I might guess 3-6 hours but I'm kinda pulling a number out of the air. This week I did work broken up over many small chunks so I didn't track the time quite as well.