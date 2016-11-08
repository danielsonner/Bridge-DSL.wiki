Critique by: Renata

I like your current design for describing hands.
Though I see no reason why you would want to exclude the suit symbols.
It would clutter up the display slightly for experts but it would be immensely helpful for beginners like me.
Using unicode symbols for the suites would also make it more readable than using H, S, D, C.
Another benefit of displaying the suits is that you can omit the dash when the hand doesn't have any cards in a particular suit.
You can just display the suit's symbol when a hand lacks any cards of that suit.
This would eliminate the dash without causing ambiguity if the north or south hand is missing a suit.

On the topic of entering cards, I think if the user interfaces with the program through a REPL loop, it would still be a DSL.
The user's input would still have to conform to your DSL's syntax.

If the user inputs cards as the game is played, this can be a simple way to enter what cards are played in each trick.
The program can then infer which player is playing a particular card.

I think entering redundant information for the sake of checking legality would be frustrating for the user.
I like the idea that the program could ask the user to confirm the inferred hand based on the users' previous input.