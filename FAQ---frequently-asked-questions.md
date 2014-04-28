# Frequently asked questions

> How do I make a Likert-scale?

There's a number of ways, but the most popular one is to write `rating_button 5` in the type column and put the lower pole in the choice1, the upper pole in the choice2 column. That way you'll see the choice1 and the choice2 text, and in between 5 buttons.
If you want to anchor each level, you would probably prefer `mc_button`, where you would put all choices in the columns choice1 to choice5.

> How can I show someone else what I've got so far, i.e. let someone look onto and fill out the survey?

You have to create a run, put the survey in a run, make that run public and send them the link to the run. Soon, we will make it possible to share access-links without making the run public.

> How can I make a survey with many connected pages (that cannot be returned to once turned) instead of a long list of questions?

Insert items of type "submit" wherever you want a page break. Users will only progress once all preceding items have been answered.


> Is the formr-Output well compatible with SPSS?

You can export Excel tables which are easy to get into SPSS. There’s also CSV and TSV, both of which can be imported into SPSS too.
There are a few niceties to using R (e.g. auto-aggregation of scales and computation of alphas, you can simulate data based on the item tables if you want to test your feedback), but it isn't necessary at all. And of course, using R you have wide array of choices to export data to CSV, Stata, Excel etc.