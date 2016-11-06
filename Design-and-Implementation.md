# Language design and implementation overview

## Language design
A user writes a program by typing in a hand and an auction. They can then specify the order in which cards are played.  The computational model is data interpretation.  The basic datastructure for my DSL are Auction (describes the auction), Vulnerability (describes the vulnerability - may be part of auction if that's easier/better), Hand (describes a hand), Deal (describes 4 hands), and CardPlay (describes the order in which the cards are played). There isn't really any control flow associated with my program.  The closest thing to a control flow will be the user specifying what they want to display.  The things they may want to display are each of the datastructures except for CardPlay or they may want to display Hand or Auction after some number of tricks or bids. Some hands may be hidden (not displayed).

My input will definitely require the vulnerability, auction, and hands to be entered. Vulnerability and auction will be optional. Not all four hands must be entered, but at least one must be entered.  If three hands are entered the fourth will be generated.

If there are illegal bids, card play sequences, or hands (e.g. 14 cards in a hand) the user will be alerted to this fact with an appropriate error message when they attempt to run the program. I don't think I'm planning on providing any tool support for my langauge.

The only other computer DSL in my domain that I am aware of is the .lin format offered by bridgebase.  I have talked about this format in the project description and plan.  The primary reasons I think there is a need for my DSL even though the .lin format exists is that it is not very human readable or easy to enter a hand in the .lin format and aside from uploading to BridgeBase.com I'm not sure how to easily do things with the .lin format.  There are also "DSLs" used to describe bridge hands in speech where many bridge players use slang terms and abbreviations to talk about the hand.  For instance one might say "I was white on red" to denote that their partnership was not vulnerable and the other partnership was vulnerable. They might also says something like "I opened one spade in 3rd seat and partner raised to two ending the auction" by which one can infer that the opponents passed throughout and that before the opening bidders bid there were two passes and that after the opening bid of 1s the opener passed. Similar slang exists for describing ones hand or the opponents hand such as saying I held "Ace King fifth, three small, jack tight, queen fourth" would convey the hand AKxxx of spades, xxx of hearts, J of diamonds, and Qxxx of clubs (where x denotes a small spot card). Finally, there is the domain of bridge writing, which contains hand and auction diagrams as well as end positions.  These are fairly uniform, although there is still some differences.  I have a somewhat extensive library of bridge books that I can use to examine the diagrams and auctions. Also [this](http://www.rpbridge.net/7z69.htm) is by a bridge write I have a great deal of respect for and gives his opinion on how hands should be formatted in text.
## Example computations
For this section I will enumerate use cases that I would like to support.

1. Entering a hand diagram for four players and displaying it in full
2. Entering a hand diagram for four players and just displaying two or three of the hands.
3. Entering a hand diagram for three players and displaying all four hands (using autocompletion)
4. Any of the above plus entering and displaying an auction.
5. Entering a partial auction and 1-4 hands and displaying the hands and partial auction
6. Entering a hand and a sequence of players and generating two diagrams: one at the start and one after n tricks
7. The same as above but just one diagram after n tricks
8. Entering the auction and the sequence of players and the hands and displaying the auction, the hand at the start, and the sequencee of plays.
9. Any of the above plus showing the vulnerability.

## Language implementation
I will write this as an internal language.  There are two main reasons I want to write this as internal.  The first reason is that it will allow it to be easily incorporated into other types of bridge playing software.  If people want to write a bot to play bridge while my DSL won't support doing this, they could use my DSL for the hand record and then use the host language to write the bot.  Additionally if one wants to write a bridge playing program for humans to play on, one could leverage my DSL with the host language to make this happen, using my DSL to keep track of the hand that is dealt and the auction as it is progressing.  The second reason is that I really like the techniques for writing internal DSLs and I'd like to use this project as a chance to further explore those techniques.  

I will use Scala as my host language since we have spent a fair amount of class time learning internal techniques in scala and scala is designed as a DSL playground.

