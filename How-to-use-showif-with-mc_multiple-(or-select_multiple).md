For an mc_multiple (or select_multiple, or any item that allows multiple responses) values are stored comma-separated, e.g

```
1, 4, 7
1, 2, 3
4, 7
```

If you want to show an item only for a specific combo do `item == "4, 7"`

If you want 4 and 7 both to be checked, but others are allowed too, it's a little more complicated

`item %contains_word% "4" & item %contains_word% "7"`

Use `&` (and) here. With `|` (or), the item would show as soon as either one is checked.

Or if you simply want one to be checked

`item %contains_word% "4"` 

You need to use `%contains_word%` instead of simply `%contains%` so that the showif triggers for "4" but does not trigger for "14".

Keep the quotes around the number (`"4"`, not `4`). R accepts both, but the live check in the participant's browser only understands the quoted form. For the same reason, put a negation in parentheses: `!(item %contains_word% "4")`.

In a Form (v2) survey, showifs are JavaScript instead of R. There you write `contains(item, 4) && contains(item, 7)`, and `item == "4, 7"` doesn't work, because the checked values are a list.

Notably, the default quotation marks of OpenOffice (“”) will not work. It is better to copy the quotation marks from this page: ""


[Example table](https://docs.google.com/spreadsheets/d/1AE2mPUtsEISHlWqRggBJpIiVho8nzdCybgQ1ozyUCVs/edit#gid=0)