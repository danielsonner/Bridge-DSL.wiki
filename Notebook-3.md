# Design notebook entry

## Last week's critique

I didn't receive a written up critique :( From discussions in class I did get various ideas that I found helpful. Watching people try to use the language made me think I should add more documentation to make things slightly more clear, although they had a pretty good time with the super minimal documentation I provided. I've added to my to-do list based off this weeks interaction with the language that I should provide autocapitalization for honors, since the testers inputted honors using lower case and it would be nicer if they were displayed in upper case anyways.

## Description

This week I was primarily adding vulnerability and features. It took a bit of thinking as to how I wanted to add vulnerability (see thoughts in [preliminary evaluation](https://github.com/danielsonner/Bridge-DSL/wiki/Preliminary-evaluation)). I also added a literal extension making it much much nicer to input a sequence of cards played.  Finally I added a features to allow the user to hide 3 or 4 hands, which I think is a very useful feature for presenting bid or play problems (if you show all 4 hands people tend to give the answer is right based off the cards they shouldn't have knowledge of rather than giving the answer that is most probable to be correct without knowing the information they shouldn't). The final thing I did this week was spend some time thinking about the design work I've already done and the features I still want to add.  I concluded I was quite pleased with my design this far, and I've enumerated a list of features I would like to add going forward, although I'm sure I won't be able to implement all of them. I was especially pleased with my groups ability to take the image of a bridge hand and use my DSL to construct and display the auction and hand.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

At this point I think I am just adding features. The list of features that I think might be cool to have are the following.  I know I won't be able to get to all of them in the scope of this class, but hopefully I will be able to get to a many of them.
* Improve Hiding Certain Hands
* Annotations for play and bidding
* Infer 3rd Hand
* Display a play diagram
* Autocapitalize KQJTA
* Nicer errors
* Make an external DSL
* Perhaps human speech like description of played hand to hand
* Double dummy analysis of a hand (definitely won't get to during class)

If I want to take a break from adding features other things I could do are add unit testing and documentation.

**What questions do you have for your critique partners? How can they best help
you?**

What do you think of the design decision for how to enter vulnerability? [This](https://github.com/danielsonner/Bridge-DSL/blob/master/internal/src/Program.scala) sample program shows how I am displaying the vulnerability None Vul.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

About 3 hours I think.