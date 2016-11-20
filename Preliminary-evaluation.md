To evaluate my design I have shown it to my review group and had them try to work with it. With the following fairly simple instructions they were able to display a bridge hand and auction from an image of a bridge hand and auction:
```
Auctions are entered with bids separated by spaces.
Use - to indicate no ability to bid (P for pass). W always starts the bidding.
Hands are entered as strings with 's', 'h', 'd', and 'c' to indicate the end of a suit
To create a deal, the incantation Deal(N,E,S,W) must be used where N, E, S, W are hands.
Deals and auction have display functions.
```
I think their ability to do this is a good sign that it is meeting its goal of being simple and intuitive. I did not, however, test their ability to use some of the features.  At some point I think I should probably create some more documentation to help users understand how to use the language. I'm particularly pleased, however, that they were able to do a basic and still very useful thing with the language.

There are various things that could be improved. There are a number of features I would like to add which I will document in my notebook. I'm really quite pleased with the syntax for doing the basic things I had my group do. The only line I might want to improve is:
`val fullDeal = Deal(N,E,S,W)`
It feels a bit like an unnecessary incantation in the language, but I'm not quite sure how to get rid of it or improve it.  I'm not entirely sure whether it does need to get improved, since I can see some reasons for keeping it (there must be some way to refer to the full deal and there is some value to explicitly naming it).

From the [evaluation plan](https://github.com/danielsonner/Bridge-DSL/wiki/Project-Plan) I have tested the ease/difficulty with which a user can input a hand and that has been quite successful.  They also did input a hand incorrectly and were able to fix it with very little trouble. I have not yet tested how an experienced bridge player other than myself views the hand, although when I look at the output of the program I do think it is very clean and easy to understand. I should at some point bring a sample output to the bridge club and ask my bridge friends to take a look and see what they think. My last metric for the language was how much one can say with the language. I have achieved what I wrote the bare minimum would be, which is a hand and an auction, and I have added various features. I added the feature to show the hand after a number of tricks which I also mentioned would be useful. I think the by the metric of amount one can say with the language I am doing a great job adding features, but there is still a lot more features that it would be nice to have.

One place I ran into a little trouble was when I was considering how I wanted to display vulnerability.  Originally I wanted the user to specify it must like thee specify a hand or anything else where they might write something like:
`val vul = "None Vul"` 
However, this was not implementable because scala would not know what to interpret the string as (since Hand's, Auctions, and Play Diagrams are also strings).  Potential workarounds for this would be either to have a more specific method than display to call for displaying vulnerability, however I do not like the idea of using a non uniform method for displaying hands, auctions, deals, and vulnerabilities.  I think this puts an unnecessary burden for the user to memorize multiple functions that all do the action of display and there is no design reason for the names to be different. Another workaround would be to make the user specify the types explicitly.  This adds a slight annoyance to the user, but seemed like an ok option. The option I went with, however, was to add the displaying of vulnerability as an optional parameter on the auction's display function. I did this because it is relatively little information that needs to be written (a string of about 8 characters), so there doesn't feel like a pressing need to have it saved as a variable.  Additionally it makes some bridge sense to have the vulnerability be lumped in with the auction since vulnerability primarily impacts the bidding (it does have a slight impact on play too, but much much more impact on the bidding).

What is left on this project I believe is primarily supporting more features.  Currently the list of features that I think would be cool to support are the following.  I certainly won't be able to implement all of them, but I hope to implement a bunch of them.
* Improve Hiding Certain Hands
* Annotations for play and bidding
* Infer 3rd Hand
* Display a play diagram
* Autocapitalize KQJTA
* Nicer errors
* Make an external DSL
* Perhaps human speech like description of played hand to hand
* Double dummy analysis of a hand (definitely won't get to during class)