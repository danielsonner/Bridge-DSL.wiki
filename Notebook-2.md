# Design notebook entry

## Last week's critique

I've added suit symbols based off last week's critique and I like it much better. I'm on the fence about whether to omit the dash or not for a voided suit. Certainly I don't want the user to have to type it but I think I like having the dash there even when is the suit symbol showing that there is obviously a void. I also like the idea about inferring a hand based of previous inputs. I didn't get to implementing it this week because I think there were some more core fundamental features that had priority and I also really wanted to make the users entering basic information look nicer (via literal extensions and such). I plan on implementing thee possibility to infer a hand based off the other 3 hands in future week(s).

## Description

I spent time this week building the prototype that is pretty nice for the most basic things.  I greatly improved how a user can input the auction and their hands (this was previously just shakily hacked together as proof of concept) and I am currently pretty pleased with the way a user will enter this information. See [here](https://github.com/danielsonner/Bridge-DSL/blob/master/internal/src/Program.scala) for a sample program showing the syntax. I also made some features work such as displaying the auction after a certain number of bids work. Also made the output a bit nicer.  Here are some sample runs of the program (note that the auction doesn't make sense after P P P P -- just trying to show what a long auction would look like).

Full auction, full hand, hand at interesting end position:
```
 W   N   E   S
 -   -   3♦  3NT
 P   P   P   P  
 4♣  4♦  4♥  4♠ 
 6NT P   7NT P  
 P   x   P   P  
 xx  AP 
             ♠T653
             ♥KQ54
             ♣7
             ♦KJ85
♠QJ872                    ♠-
♥AJ972                    ♥T3
♣98                       ♣KJT6432
♦T                        ♦Q943

             ♠AK94
             ♥86
             ♣AQ4
             ♦A762

             ♠T65
             ♥54
             ♣
             ♦J8
♠QJ8                      ♠
♥AJ7                      ♥
♣9                        ♣KJT64
♦                         ♦Q9

             ♠K94
             ♥
             ♣A4
             ♦76
```
A diagram with a bidding problem with hands shown:
```
 W   N   E   S
 -   -   3♦  ?
             ♠T653
             ♥KQ54
             ♣7
             ♦KJ85
♠QJ872                    ♠-
♥AJ972                    ♥T3
♣98                       ♣KJT6432
♦T                        ♦Q943

             ♠AK94
             ♥86
             ♣AQ4
             ♦A762
```

I still need to implement only showing some hands (i.e. hiding particular hands). I still need to implement figuring out the 4th hand based off the other 3. I need to significantly improve the ease in which a user can enter the list of cards that have been played. I need to consider how happy I am with the current idea of how cards are played. I also should step back and evaluate how happy I am overall with everything I've done so far this coming week.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I think the most pressing issue is entering hands in a more nice manner. Aside from that there is still a little bit of incantation in the Program.scala that I would like to remove. Additionally there are a number of features I would like to add, such as inferring a 4th hand.

**What questions do you have for your critique partners? How can they best help
you?**

How does the design so far seem to you, understanding that the playDiagram clearly needs improvement? Do you have thoughts about what features you think should be a high priority?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

6-7 hours
