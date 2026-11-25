*This page used to rely on a script in a Pause's text. Many formr instances don't run scripts that study authors write, and then that script does nothing. The two ways below work without one.*

Sometimes you want to show participants feedback. Usually, people would use a Stop button for this and end their study at the feedback, so that participants can return to the feedback later. 

However, sometimes you may want to continue the study after showing a full-page feedback (maybe the feedback is an intervention and you would like to measure its effects). 

You can put the feedback inside a survey, but you can also use a Pause to make sure people view the feedback for at least two minutes (for example). Below, you can find out how.

## On a survey page

Put the feedback in a `note` item. Its label can hold Markdown and R code, like a Pause's text. Below it, put a `submit` item with a negative number after its type. For example:

- Pos. 10. a survey called `big5`, which assesses the big 5 personality traits.
- Pos. 20. a survey called `feedback` with these two items:

| type | name | label |
|------|------|-------|
| note | big5_feedback | Your extraversion score is `` `r big5$extraversion` ``. |
| submit -120000 | read_feedback | Go on |

- Pos. 30. the rest of your study.

The number is in milliseconds, so `-120000` is two minutes. The Go on button stays greyed out for that long, with a bar that counts down, and then the participant can click it. A positive number does the opposite: it sends the page by itself after that time. The button is part of formr's own scripts, so it works in classic and Form (v2) surveys, also on instances that don't run study authors' scripts. If the participant reloads the page, the two minutes start again.

## With a Pause

Set the Pause to wait 2 minutes and leave *relative to* empty, so formr counts from when the participant arrived at the Pause. Put the feedback in the Pause's text.

```json
{
    "units": [
        {
            "type": "Pause",
            "description": "",
            "position": 10,
            "special": "",
            "wait_until_time": "",
            "wait_until_date": "",
            "wait_minutes": 2,
            "relative_to": "",
            "body": "Here is your feedback. The study goes on in 2 minutes."
        }
    ]
}
```

The participant sees the text until the two minutes are over. Then formr moves them on to the next module, and the open page reloads by itself and shows it. If that doesn't happen within a couple of minutes, the page asks them to reload it. Older formr versions didn't reload the page, so participants stayed on it until they reloaded it themselves.

This page used to suggest a second Pause for this, with `relative_to` set to `2` and no wait. That doesn't work: *relative to* takes R code that gives a date and time, or `TRUE` or `FALSE`, so formr reports `2` as an error. Use the wait of 2 minutes above.

## With a script (only where study scripts run)

On instances that run study authors' scripts, you can show a "Go on" button after two minutes with a script in the Pause's text. The people who run a formr instance can switch these scripts off, or allow them only for studies they approved. Then the script doesn't run and the button never shows up, so prefer the ways above.

```json
{
    "units": [
        {
            "type": "Pause",
            "description": "",
            "position": 10,
            "special": "",
            "wait_until_time": "",
            "wait_until_date": "",
            "wait_minutes": 2,
            "relative_to": "",
            "body": "Wait 2 minutes.\r\n\r\n<a id=\"go_on_button\" style=\"visibility:hidden;\" class=\"btn\" href=\"\">Go on<\/a>\r\n\r\n<script>\r\nwindow.setTimeout(function() {\r\n    $(\"#go_on_button\").css(\"visibility\", \"visible\");\r\n},  2 * 60 * 1000);\r\n<\/script>"
        }
    ]
}
```

The button reloads the page (`href=""`). It used to link to `/`, which only leads back to the study where the study has an address of its own (e.g. `https://my-study.formr.org`).
