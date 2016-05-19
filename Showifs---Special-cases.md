Showifs are a convenient way to dynamically alter your study depending on your participant's answers.
Items with a showif are only displayed if the condition specified in the showif is met. 
But what if you want a specific item to be seen from the start, but to vanish if certain conditions are met?
This is a special case for a showif.
Consider following example:

You have a pretty tricky item and want to allow participants to decide whether they can answer it or not - in case they cannot, you want to hide the item. For that to work out, your participants must be able to see the item in question first and it has to vanish after they decide that they cannot answer it.
The name of the item that asks your participants whether they can answer the tricky item or not would be _check_ and the choices for that item would be _1 = yes_ and _2 =no_.

So,the solution to your problem would be to add a showif to your tricky item that says _typeof check = "undefined"||check == 1//js_only_. In this case, your tricky item is shown to your participants, as long as the check-item is undefined (aka not filled in) or was answered with "yes".

In your excel-sheet, it should look like this:

type	         name	                  showif	  label	                                       choice1	choice2
mc_button	check		                          Can you answer the following question?	yes	no
mc_button	tricky_item     typeof check="undefined"  Very tricky question.	                        yes	no
                                ||check==1//js_only

