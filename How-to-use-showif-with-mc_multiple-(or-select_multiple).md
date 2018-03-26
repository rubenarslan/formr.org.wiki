For an mc_multiple (or select_multiple, or any item that allows multiple responses) values are stored comma-separated, e.g

```
1, 4, 7
1, 2, 3
4, 7
```

If you want to show an item only for a specific combo do `item == "4, 7"`

If you want 4 and 7 both to be checked, but others are allowed too, it's more complicated

`item %contains% "4" | item %contains% "7"`

Or if you simply want one to be checked

`item %contains% "4"` (but be careful if your possible values go up to 14).

