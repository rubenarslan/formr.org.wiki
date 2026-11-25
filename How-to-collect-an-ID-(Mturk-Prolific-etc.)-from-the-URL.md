Often, you'll want to connect a formr survey to a participant pool such as Prolific Academic or Amazon MTurk.
For many of these platforms, users have worker ids. They can enter these by hand, but it is an error-prone process.
Preferably, they get a customised link that will include their worker id, so that formr stores it automatically.

## Here's how.
### Receive people
Panels add the ID to your study's link as a URL parameter with a name of their own. Prolific, for example, sends people to `https://my-study.formr.org/?PROLIFIC_PID=...`. Save the ID with a `get` item at the top of the first survey in your study, before its first submit button:

| type | name | label |
|------|------|-------|
| get PROLIFIC_PID | prolific_pid | Prolific ID |

The word after `get` is the name of the URL parameter (letters, digits and the underscore). Use the name your panel sends, and check it in the panel's settings or with a test link.

Don't ask the panel to send the ID as `?code=MYWORKERID`, as this page used to suggest. formr reads `code` as the participant's user code, and an ID that isn't a valid user code makes participants see "Invalid user code. Please contact the study administrator."

The item is mandatory unless you put `*` in its `optional` column. So if people open your study without the ID, they get an error on that page and can't go on.

If your survey is called `intake`, you can access the ID through R later in the study as `intake$prolific_pid`. You might want that for the next step.

### Send the ID from Prolific
For Prolific, you need to specify sending the Prolific ID with the link when setting up your survey there. The option is hidden in the advanced settings of the "study link" block (see screenshot):

![screenshot prolific](https://formr.org/assets/tmp/admin/qr_2GykU_Nd6MIzLi6q8p2AvxsqDzZny5JJdpyofmED4.png?v1568122454)

### Send them back

Some survey providers want users to come back to "complete" the study.

You can do this by adding an external unit with the completion link, like so

```
https://app.prolific.ac/submissions/complete?cc=I2PWSFRG
```

(Substituting whatever link they want to use).

Other providers may need you to additionally add the participant ID to the URL. To attach it to the link, you can add an External unit at the end of the run with the following syntax:

```r
paste0("https://surveyprovider.com?pid=", intake$prolific_pid)
```
