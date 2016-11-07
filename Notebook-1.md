# Design notebook entry

## Last week's critique

I used the feedback about looking at how the information is currently conveyed to do some research.  I found a [nice style guide](http://www.rpbridge.net/7z69.htm) which showed various ways to display the hand.  Originally I thought I'd display tens at 10 but now I think T looks better because it will allow the characters to align. I thought the idea of making a tool that uses my language was interesting, although I think that probably bridge bases tool for creating .lin files may have this idea covered and I'm not sure whether making my DSL do this too would add too much new.  I think the idea of creating an image of the hand is interesting and something I will strongly consider.  I'm not sure whether an image or text is a more convenient way to display the hand.  An image is definitely prettier but plain text is more portable and lightweight. 

## Description
I played a little bit with writing an internal DSL in scala and hacked together something that was able to display:
```
N  E  S  W
-  3d 3N AP
             T653
             KQ54
             7
             KJ85
QJ872                     -
AJ972                     T3
98                        KJT6432
T                         Q943

             AK94
             86
             AQ4
             A762
```
This upcoming week I have a lot of work to do to make the internal DSL nice to work with since right now it has minimal syntactic sugar and not enough literal extension to be easy to input a hand with, but I think it is an ok proof of concept and convinced me that doing it as an internal DSL in scala would be do-able and that there existed the types of features that I wanted.  My biggest open question is how I should input the order in which the cards are played.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

My biggest upcoming design decision is how to input the order the cards are played.  Two potentially useful things to be able to do would be to input the order for all 52 cards or to be able to input the order of the cards after a certain number of tricks (i.e. a 4 card ending that shows an interesting squeeze play).

**What questions do you have for your critique partners? How can they best help
you?**

The biggest thing I'd love advice on is your opinion about what would be a nice syntax for entering cards.  Should I support both entering all 52 cards and entering the starting hands and then the hands after n tricks or just entering all 52?  If one enters the order of play for all 52 cards should the hands also need to be entered?  My feeling on this is yes because it would provide a check about the legality of the order in which the cards were played, but perhaps it shouldn't be required and when the hands are generated from the order of the cards played this would provide a check on the play order. During last week's discussion there was the interesting idea of using a command prompt type thing to enter the cards as they are played and update the hands as the cards are played. This does seem like a nice mechanism for entering the cardplay, although I'm not quite sure how I would make this work as a DSL.  Would it be a run option that would then modify the code it is running with the play sequence?  I definitely would want the play sequence to be saved somewhere.  I suppose I could save it to an external file and then have the ability to load an external file, although that is starting to feel a little clunky and probably less readable (2 files instead of 1).

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I wasn't really keeping track but I think maybe about 3 hours...