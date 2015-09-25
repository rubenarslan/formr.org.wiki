How to...
...create a simple diary study

In a diary study participants are requested to complete a questionnaire several times or even regularly, e.g. every day for a month. Therefore, it is crucial to create a loop in the run so that participants jump back to the actual survey whenever a specific condition is fulfilled. Moreover, you probably want to send reminder emails to your participants to ensure their regular participation. 

In the following examaple you want participants to complete a daily mood questionnaire for a whole week. Such a simple diary study can be structured in the following way:

![survey](https://cloud.githubusercontent.com/assets/9640411/5381217/742d6fde-809f-11e4-9a0a-d082bf0904e3.jpg)

Before the actual diary study begins, you can inquire personal information and participants' email adresses.This questionnaire appears only once.

![pause](https://cloud.githubusercontent.com/assets/9640411/5381220/74323820-809f-11e4-92e6-d514f6b3a5d7.jpg)

The pause ensures that participants can only complete the survey when a specific time of the day is reached (e.g. 6pm). Before that time the survey is not accessible. 

![email](https://cloud.githubusercontent.com/assets/9640411/5381221/74326016-809f-11e4-8737-c838f2060cb7.jpg)

At 6 pm an email invitation with the link to the study is sent. Participants are now asked to complete the survey.

![skip](https://cloud.githubusercontent.com/assets/9640411/5381218/742ff8ee-809f-11e4-8de5-079566628d7d.jpg)

(Adding a Skip Forward here has some advantages which will be discussed in the section below)

![survey](https://cloud.githubusercontent.com/assets/9640411/5381217/742d6fde-809f-11e4-9a0a-d082bf0904e3.jpg)

When participants follow the link the actual survey called “diary” containing your diary questions is now accessible. 

![skip_backwards](https://cloud.githubusercontent.com/assets/9640411/5381222/74326408-809f-11e4-8125-e4283863adf5.jpg)

With the aid of a Skip Backward participants jump back to the pause (position 2) after they completed the survey. 

![stop](https://cloud.githubusercontent.com/assets/9640411/5381219/743162ec-809f-11e4-8897-86aee59b709c.jpg)

A Stop point indicates the end of your diary study. Participants only arrive here when the survey was completed as often as requested, i.e. 7 days in a row. 

Further explanations:
Starting at 1, participants would complete the short questionnaire about personal information. They could do that whenever they follow the link, but thereafter they would have to wait until 6pm before the real diary survey is accessible. (At 6pm participants would also receive an invitation/ a reminder email.) After the completion, the Skip Backward would send the participants back to the pause, where you could thank them and give the instruction to close their web browser. Once it is 6pm again, participants would automatically receive another invitation and complete the diary again and so on. Once this cycle was repeated 7 times, the study is over. 

Adding a Skip Forward:
Adding a Skip Forward to the run can be really beneficial in some cases:
In the preceding run the diary survey is accessible after 6pm which also includes 11 pm, 3am or 5 pm. That means, when the participant does not react, i.e., complete the survey in the evening, the diary stays accessible during the whole day and thereafter. A Skip Forward alows to integrate a further condition: If the participant reacts within 7 hours, which means he or she follows the link, everything goes on as described above. If the participant does not react the Skip Forward skips the diary survey and jumps directly to the Skip Backward and consequently to the pause. Thus the next diary will only be accessible after 6pm.

You can combine the present example of a diary study with further elements, such as a personalized feedback for participants or additional conditions.

Some Screenshots of the run for a diary study:

![pause_beschriftet](https://cloud.githubusercontent.com/assets/9640411/5381195/54f53142-809f-11e4-83f5-1a8b22a0f78f.jpg)

![skip_forward](https://cloud.githubusercontent.com/assets/9640411/5381206/5e9bb086-809f-11e4-8852-bc555b751eb0.jpg)

![skip_back_and_stop_beschriftet](https://cloud.githubusercontent.com/assets/9640411/5381197/5ab2ad58-809f-11e4-8ed2-0400af85edfb.jpg)

![hase-wiederkaeuer](https://cloud.githubusercontent.com/assets/14094281/10095173/0e7c3c72-6368-11e5-982e-fcefd8a5d83d.jpg)
