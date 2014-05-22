###How to...
#####...generate a link to another study
If you want to connect two runs in one study you have to generate a link that leads your participants from run1 to run2. It is important to monitor which results belong to which participant. 
The code below generates such a link: 
--Tabelle1---
![](https://cloud.githubusercontent.com/assets/7149879/3052510/bc45d46c-e19b-11e3-8fd8-eb890f966c41.jpg)

Um im Nachhinein feststellen zu können, welche Daten aus study2 zu welchen Daten aus study1 gehören, muss das survey für study1 (zumindest teilweise) den session code von study1 in den eigenen Daten abspeichern. Dies erreicht man, indem man im excel sheet für study2 folgendes item ganz am Anfang einfügt: get anchor (als type).
In den Ergebnissen für dieses survey wird nun unter dem Namen, den Sie diesem item gegeben haben, der Teil des session codes angezeigt, der in dem von Ihnen generierten Link zu finden ist (in unserem Beispiel sind das die ersten 20 Zufallszahlen des session codes). So kann man im Nachhinein die Daten aus study2 über den session code den dazugehörigen Daten aus study1 zuordnen. 

![](https://cloud.githubusercontent.com/assets/7149879/3052514/c1c535fe-e19b-11e3-853f-b336a6019303.jpg)

The session code of study1 (can be found under ´show results´)
![](https://cloud.githubusercontent.com/assets/7149879/3052518/c60e3836-e19b-11e3-85e9-dcd725384738.jpg)
In the results of study2 (´P_anchor´ is the get anchor item, that gets the session code of study1):
![](https://cloud.githubusercontent.com/assets/7149879/3052517/c3f55e26-e19b-11e3-8f2e-5c3c694a1627.jpg)