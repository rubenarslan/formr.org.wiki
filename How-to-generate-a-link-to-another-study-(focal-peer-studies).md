###How to...
#####...generate a link to another study
If you want to connect two runs in one study you have to generate a link that leads your participants from run1 to run2. It is important to monitor which results belong to which participant. 
The code below generates such a link: 
--Tabelle1---
![](https://cloud.githubusercontent.com/assets/7149879/3052510/bc45d46c-e19b-11e3-8fd8-eb890f966c41.jpg)

To determine in the end which data from study 1 and 2 belong together, the results of study2 must involve the individual session codes of the participants from study1. Therefore, you can add the following item to the beginning of the excel sheet of study2: "get anchor" (in the column "type").
As always you can give that item a self-chosen name. In the results of this survey under this name you can find the part of the session code which is included in the generated link (in our example the first 20 digits of the session codes are used). 
With the help of the session code you can in the end couple the data from study2 with the data from study1.

![](https://cloud.githubusercontent.com/assets/7149879/3052514/c1c535fe-e19b-11e3-853f-b336a6019303.jpg)

The session code of study1 (can be found under ´show results´)
![](https://cloud.githubusercontent.com/assets/7149879/3052518/c60e3836-e19b-11e3-85e9-dcd725384738.jpg)
In the results of study2 (´P_anchor´ is the get anchor item, that gets the session code of study1):
![](https://cloud.githubusercontent.com/assets/7149879/3052517/c3f55e26-e19b-11e3-8f2e-5c3c694a1627.jpg)