# Sending text messages via formr

To support a wide variety of providers, we simply provide R functions which will "call" the respective text messaging providers and transmit your text. This way, you can implement similar functions for other providers and aren't tied to the ones we use.

To send a text message via formr using Clickatell, follow these steps:

1. Create a Clickatell account. It’s important that you have access to the Developers’ Central platform, thus, if asked, choose the developers account over a "normal user"-account. 

2. You have to create a REST API: Within the Clickatell-Developers’ Central select "APIs - Set up a new API" and "Add REST API". You have now added a REST API with an authentication token that consists of a sequence of characters and numbers. If you didn’t copy the token directly you can find a list of all generated APIs under "APIs - Manage APIs". If you click on "Info and Help" you will find the authentication token.

3. Store the token in formr as an R Secret, so that it isn't written into your study (anyone who can see your study's modules, or an export of it, would see it there). In your study's settings, open the *R Secrets* tab and add a secret named `clickatell_token` with the token as its value. Your R code reads it as `.formr$secret_clickatell_token`. Write it out like that, because formr only sends a secret to R if your code contains its full name.

4. In formr, add an "External" module to your run (at the position where you want your text to be sent).

5. Now you have two options:

   a) If you want formr to keep trying when the text message can't be sent (e.g. because the provider is down), and your formr version tries again after an error (see the explanation below), write this into the box: 
      ```r
      sent <- text_message_clickatell("49163777848484", 
         paste0("Hi dear user, please take part in our study again: ", .formr$login_link), 
         .formr$secret_clickatell_token)
      if (!sent) stop("The text message could not be sent.")
      FALSE
      ```
   
   b) If you'd rather try only once (maybe because you're not sure the number is right, etc.), write this into the box:
      ```r
      text_message_clickatell("49163777848484", 
         paste0("Hi dear user, please take part in our study again: ", .formr$login_link), 
         .formr$secret_clickatell_token)
      FALSE
      ```

      __Explanation for a/b:__ To formr, if the R code inside "External" returns an address (starting with `http`), it
      sends the participant there. If it returns anything else, e.g. `FALSE`, it understands "done there, go on here".
      The R function returns `TRUE` on success and `FALSE` on failure, so in (a) `stop()` turns a failure into an R
      error. After an error, newer formr versions try the External again every 10 minutes (unless your instance changed
      that) and email you about it; the participant stays at this module until it works, so (a) only suits errors that
      go away. Older versions, including the public releases up to 1.7.1, don't try again by themselves: the
      participant stays at the module until they open the study or you move them on. There, use (b), or give the
      External an expiry. This page used to put a `!` in front of the call for (a). That no longer retries, because formr also goes
      on after `TRUE`.

6. Change "49163777848484" to the variable, that contains the numbers of your participants, e.g. contact$mobile. You can also start with changing it to your own number to try if your SMS-module works. Either way, this is where you define who receives your message.

7. `.formr$login_link` is the participant's own link to your study, with their user code. formr fills it in, so you don't have to build the link yourself.

8. Your final SMS-module could look similar to this:

      ```r
      text_message_clickatell(contact$mobile, 
         paste0("Hi dear user, please take part in our study again: ", .formr$login_link), 
         .formr$secret_clickatell_token)
      FALSE
      ```

Of course you don't have to use Clickatell. Install the [formr R package](https://github.com/rubenarslan/formr/) and experiment with the other providers and look up how to use them with `?text_message_twilio()` or `?text_message_massenversand()`. You can also examine the code to see how such a text message providers is called using R and maybe adapt it to your own needs. Below you can see a sample script for Clickatell.

### Little problems
If you want to use "special" (e.g. üäö, not in the [GSM character set](http://en.wikipedia.org/wiki/GSM_03.38#GSM_7-bit_default_alphabet_and_extension_table_of_3GPP_TS_23.038_.2F_GSM_03.38
)) characters, Clickatell will make things difficult for you. You can use UTF-8, but then a text can have only 70 characters. It's technically possible in principle to get 160 characters and send regional characters, but Clickatell doesn't do that. 

## Clickatell

```r
library(httr)
To = "492222" # retrieve the stored phone number, you would use something like survey$mobile_number
Body = paste0("Hey, click this link: ", .formr$login_link)
Token = .formr$secret_clickatell_token # the R Secret from step 3
result = POST(
    "https://api.clickatell.com/rest/message", 
    verbose(), # so you can see what is happening
    add_headers(
	"X-Version" = 1,
	"Content-Type" = "application/json",
	"Authorization" = paste("Bearer", Token),
	"accept" = "application/json"
	), 
    body = paste0('{"to":["',To,'"],"text":"',Body,'"}')
)
(result2 = content(result))

if(!is.null(result2$error_code)) stop("The text message could not be sent.") # formr may try again later, see step 5
FALSE
```