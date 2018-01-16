Often, you'll want to connect a formr survey to a participant pool such as Prolific Academic or Amazon Mturk.
For many of these platforms, users have worker ids. They can enter these by hand, but it is an error-prone process.
Preferably, they get a customised link that will include their worker id, so that formr stores it automatically.

## Here's how.
Here is an [example spreadsheet](https://docs.google.com/spreadsheets/d/1A2miyPCIxcq9eO2KqarkESypeOlFVhFTgFilCZHJIbI/edit#gid=0). It expects people to show up to your study with a link ending in `?code=MYWORKERID`.

If they enter without it, they will be blocked from participating.
Try it out: https://formr.org/get_id_from_link

https://formr.org/get_id_from_link?code=MYWORKERID1020 on the other hand should work (you might have to open it in an incognito window to reset cookies).