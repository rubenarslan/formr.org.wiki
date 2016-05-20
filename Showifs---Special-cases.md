Showifs are a convenient way to dynamically alter your study depending on your participant's answers.
Items with a showif are only displayed if the condition specified in the showif is met. 


## I want a specific item to be seen from the start, but to vanish if certain conditions are met
This is a special case for a showif.
Consider the following example:

>You have a pretty tricky item and want to allow participants to decide whether they can answer it or not - in case they cannot, you want to hide the item. For that to work out, your participants must be able to see the item in question first and it has to vanish after they decide that they cannot answer it.
The name of the item that asks your participants whether they can answer the tricky item or not would be _check_ and the choices for that item would be _1 = yes_ and _2 =no_.

So,the solution to your problem would be to add a showif to your tricky item that says:

`typeof check = "undefined" || check == 1 //js_only`

In this case, your tricky item is shown to your participants, as long as the check-item is undefined (aka not filled in) or was answered with "yes". The `//js_only` is necessary, because you only want to check this item on the users' side.

In your item-sheet, it should look like this:

![](https://cloud.githubusercontent.com/assets/7149879/15396697/7de60784-1ddd-11e6-81eb-bc46cbae2935.png)


