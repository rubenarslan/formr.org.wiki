# Frequently asked questions

> How do I make a Likert-scale?

There's a number of ways, but the most popular one is to write `rating_button 5` in the type column and put the lower pole in the choice1, the upper in the choice2 column. That way you'll see the choice1 and the choice2 text, and in between 5 buttons.
If you want to anchor each level, you would probably prefer `mc_button`, where you would put all choices in the columns choice1 to choice5.