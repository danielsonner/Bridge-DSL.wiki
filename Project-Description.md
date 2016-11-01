# Project description

## Motivation
This project is useful because bridge players often talk about hands after they
have been played and I as a bridge player have had difficulty sharing hands easily
electronically.  Additionally I think that describing a bridge hand is very language
like so it interesting to translate from the verbal language one might use to talk
about a hand to the domain specific language to record a hand on the computer.
## Language domain
The domain is the card game bridge.  This domain is a lot of fun and some people
take the game very seriously and study past hands and books with a lot of rigor.
These people could benefit from having a nice DSL to use to record past hands
and share them with people.

[BridgeBase](http://www.bridgebase.com) offers the ability to export hands in a
.lin format, however this is hard to read.  Here is an example of a hand I
played: 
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

I think this could be more readable to humans.  Also I have difficulty finding
a way to process this data without writing something myself. It is nice that
you can do double dummy analysis and click through the tricks in the order that
they were played if you upload a .lin file to bridgebase. The main thing that this
doesnt offer is an easy way to share this hand with friends unless they want to
be sent the file and then upload it to bridgebase.  I would like to have a way
to output in an easy to read manner the hand and send it via email or social
media to my friends without having to force them to make a bridgebase account
and figure out how it works and without going through the clunky procedure of
screenshotting a hand.
## Language design
Writing a program is writing a description of the hand and should feel as natural
and easy as possible.  When a program runs it will take the input by the user and display it in a nice
manner.  This might consist of creating a bridge diagram based off the input. It
could also be showing some end position -- that is showing the state of the cards
after some number of cards have been played. Another useful thing a user could do
when running the program would be to show some of the hands but not others. This
would be useful for sharing a hand that they want to ask someone how they would
play it without giving away what the right answer is (you could determine the
right answer (for some definition of right) if you could see the opponents hand).
Another use would be to show some or all of the hands a part of the bidding sequence
(remember that bidding is what players do during the "auction" phase of the game)
in order to query other bridge players about what they would have bid without
revealing what they actually did. I think it would be very cool if you could write
in a hand in a way that is convenient for you and then run the program to show the
hand or whatever part of the hand you want to show in a way that is convenient for
others. I would like this format to be easily sharable. One place I wish I could
share bridge hands easily is on social media like Facebook, where currently I think
the best way to share a hand is by sharing an image of a hand, which seems a bit
clunky to me.