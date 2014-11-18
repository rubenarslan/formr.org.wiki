###How to...

#####...generate a link to another study
If you want to connect two runs in one study you have to generate a link that leads your participants from run1 to run2. In our case we want to connect a self-rating(1) with a peer-report(2). 

(1) Self-report: <br>
Name of the survey: Focal_Studie <br>Name of the run: Freundschaft_Focal <br>
(2) Peer-report: <br>
Name of the survey: Peer_Studie <br>Name of the run: Freundschaft_Peer

![](https://cloud.githubusercontent.com/assets/7149879/3052510/bc45d46c-e19b-11e3-8fd8-eb890f966c41.jpg)

When you include the following code in the run of study1 (e.g. in the stop button, in an email field or in both), a link is generated which leads participants to run2: 
`r paste0('https://dev.formr.org/Freundschaft_Peer/?anchor=',stringr::str_sub( survey_run_sessions$session, 1, 20) )` <br>
[Replace “Freundschaft_Peer” with the name of your study2.]

![stopp_button](https://cloud.githubusercontent.com/assets/9640411/5086517/df59a004-6f1d-11e4-8581-c409f1435faf.jpg)


![stopp_button](https://cloud.githubusercontent.com/assets/9640411/5086568/5b2c8c3c-6f1e-11e4-95e4-c56eb6e96ded.jpg)

To determine in the end which data from study 1 and 2 belong together, the results of study2 must involve the individual session codes of the participants from study1. Therefore, you can add the following item to the beginning of the excel sheet of study2: "get anchor" (in the column "type").
As always you can give that item a self-chosen name. In the results of this survey under this name you can find the part of the session code which is included in the generated link (in our example the first 20 digits of the session codes are used). 
With the help of the session code you can in the end couple the data from study2 with the data from study1.

![](https://cloud.githubusercontent.com/assets/7149879/3052514/c1c535fe-e19b-11e3-853f-b336a6019303.jpg)

![](file:///F:/formr/stopp_button.jpg)

The session code of study1 (can be found under ´show results´)
![](https://cloud.githubusercontent.com/assets/7149879/3052518/c60e3836-e19b-11e3-85e9-dcd725384738.jpg)
In the results of study2 (´P_anchor´ is the get anchor item, that gets the session code of study1):
![](https://cloud.githubusercontent.com/assets/7149879/3052517/c3f55e26-e19b-11e3-8f2e-5c3c694a1627.jpg)