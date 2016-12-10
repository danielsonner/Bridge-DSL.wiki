## Introduction
I've written a DSL to help people who enjoy talking about past hands in the game of bridge. It can be annoying or messy to write down bridge hands in an easy to display manner on the computer. My language makes it simple to write down bridge hands and then display various things about the hand. It's a good language for this domain because a program is easy to read and one can see the hand simply from the code, but when run it gives the user a very nice plain text representation of whatever aspect(s) of the hand they are interested in which can then be copy and pasted to whatever digital medium the user wants to use to share it with their friends, mentors, or students.

## Language design details
A user writes a program by writing a scala program since my language is an internal DSL. The manner in which they write the program is designed to feel very natural and I have made very liberal use of literal extensions in order to make it so that the user needs to type the minimum amount of language "stuff" and can instead focus on typing out just the pertinent information about the bridge hand. The basic computation model of the language is data interpretation since it is taking in data provided by the user and displaying it in a nice manner. The basic data structures in my language are Auction, Hand, Deal, and PlayDiagram. For the most part, the user does not need to worry about types, although there are some times when the user must be explicit about a type so that the literal extension doesn't get confused. These data structures hold the data that represents the various aspects of the hand, and have display functions allowing the user to output them. A simple output from my program could look like this:
```
None Vul

 W   N   E   S
 -   -   1♣  P  
 1♥  X   XX  1♠ 
 P   3♠  AP 
             ♠KQ97
             ♥A7
             ♦AT52
             ♣QT6
♠T43                      ♠A8
♥T963                     ♥KQ5
♦K87                      ♦J96
♣KJ3                      ♣A7542

             ♠J652
             ♥J842
             ♦Q43
             ♣98
```
There are a number of more advanced features possible with my DSL, but this is a good example of a very useful minimum use case that a user might want. The main things that can go wrong in the language are that the user could mis-specify a hand. In these cases an error message written by me is printed and then the stack is printed. I expect that the vast majority of users will simply read the error message I print and be able to figure out what went wrong and fix it. As an internal scala DSL any of the regular scala tools will work with my DSL. I have been developing it using Scala IDE and I think that is a good way to go. There are no similar DSLs in my domain. The closest thing is [BridgeBase](http://www.bridgebase.com) offers the ability to export hands in a .lin format, however this is hard to read.  Here is an example of a hand I
played saved in the .lin format: 
> pn|guplex,~~M12054,~
> ~M12052,~~M12053|st||md|1S58KAH269KDTKC34Q,S26JQH4D246JAC267,S349H37QAD3789C5A
> ,|rh||ah|Board 11|sv|o|mb|1N|an|notrump opener. Could have 5M. -- 2-5
> !C|mb|p|mb|2C|an|Stayman --   |mb|p|mb|2H|an|2-5 !C; 2-5 !D; 4-5 !H; 2-4 !S;
> 15-17 HC|mb|p|mb|4H|an|4+ !H; 10-13 total points |mb|p|mb|p|mb|p|pg||pc|C2|pc|
> C5|pc|CK|pc|C3|pg||pc|S7|pc|SA|pc|S6|pc|S3|pg||pc|C4|pc|C6|pc|CA|pc|CJ|pg||pc|
> D3|pc|DQ|pc|DK|pc|DA|pg||pc|SQ|pc|S4|pc|ST|pc|SK|pg||pc|H2|pc|H4|pc|HA|pc|H5|p
> g||pc|H3|pc|HT|pc|HK|pc|D4|pg||pc|CQ|pc|C7|pc|S9|pc|C8|pg||pc|DT|pc|DJ|pc|D7|p
> c|D5|pg||pc|S2|pc|HQ|pc|C9|pc|S5|pg||pc|D8|pc|H8|pc|H9|pc|D6|pg||pc|S8|pc|SJ|p
> c|H7|pc|CT|pg||pc|D9|pc|HJ|pc|H6|pc|D2|pg||

This is difficult for a human to work with. It's not obvious (although it is possible) to determine what the hand was from the file. Additionally without using BridgeBase's online tools it is very difficult to do anything with the .lin file. Moreover, the output of the .lin file can only really be used on BridgeBase's website, so in order to share it with a friend you must either get them to use BridgeBase or take a screenshot. I think my DSL offers unique advantages to the .lin format since programs are easy to read and write, and the output is in plain text which is a much lighter weight and universal output.

## Example Programs
[Here](https://github.com/danielsonner/Bridge-DSL/blob/master/internal/src/SimpleExample.scala) is a simple example program that I wrote. It's output is the example I used above. I also wrote a [complex example](https://github.com/danielsonner/Bridge-DSL/blob/master/internal/src/DetailedExamples.scala) that attempts to utilize just about every feature in my language so that if the user is looking to do something in particular with the language, they will have an example. I don't think any user would ever want to do all these things for one hand, and in fact there are multiple different auctions displayed. This example is simply to show what is possible with the language rather than to give an example of something one might want to do.

##Language Implementation
I chose to write an internal Scala DSL. I chose this because I really enjoyed programming in Scala and wanted to solidify my Scala background and work on some internal techniques. Additionally, I thought there was some value of having it as an internal DSL because if people want to build something like a bridge playing application they could utilize my DSL to print out hand records for the user. Now that the language has been implemented I think it would not be too difficult to also make an external version of the language since I did end up doing a significant amount of string parsing in an effort to make the user's life easier. 

I made use of case classes and literal extension to implement the language. Many of the case classes have a display function which is the way the user is intended to print the case classes. The process for running a program is the same as for any Scala program since it is an internal DSL. In order to display the hand it is most just a matter of string manipulation and combining for composing case classes. Since part of my goal was to learn Scala better I did try to make use of many Scala built in functions and I believe and wrote some very nice lines of code that make use of higher order functions to succinctly process lists and strings.

## Evaluation
I think my language is very DSL-y since you really cannot do much with it outside of its domain specific task. Additionally it looks quite different from the host language since it makes use of literally extending strings to my various case classes. I am particularly pleased with the low amount of stuff the user has to type outside of the hand information. I think the language does a good job of not making the user worry too much about the language and instead focus on the bridge. I was successfully able to use it to write an email explaining my thoughts on a bridge hand and send it to a group of friends who play, so I am also quite satisfied with the output it generates. I really appreciated being able to send a bridge hand analysis completely using text in email, since before I've always had to attach images of the hands. There are still some improvements that could be done. I think the biggest improvement would be to make an external version of the language. Currently there are certain circumstance where the user must give an explicit type declaration since I have multiple literal extensions from strings to different case classes. I think an external DSL would allow me to fix this problem since I wouldn't need to rely on literal extensions but could come up with a different scheme for differentiating the types (such as perhaps having the variable names imply a type). This is probably the biggest place I ran into trouble since I don't think it's very nice that sometimes the user has to give the variable types, but I also don't like the other internal alternatives I could do (such as having different names for the display functions like displayAuction displayHand etc so it would know what type to literally extend to).  Another feature I would love to add that would increase the power of the language is double dummy hand analysis. I think it would be very useful it the DSL could analyze the best result that could be gotten from the hand for you, since this might help you center your analysis. The critiques have helped me make a number of changes. I added suit symbols based on the critiques, which I think made the output looks way way better. User testing helped me identify some edge cases I should try to support (such as autocapitalizing honors). Additionally talking with my group helped me come up with ideas about how I should have the syntax look. It was also quite affirming that my group was able to construct a bridge hand from an image of a bridge hand with a simple set of instructions and no help from me.
