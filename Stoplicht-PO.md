# Inleiding
Welkom op de wiki van informatica van Wout en Rutger. We hebben drie verschillende stoplichten gemaakt met arduino. We hebben een stoplicht met voetgangersfunctie, een met buslijnfunctie en een met voetgangersfunctie en met buslijnfunctie. De opdracht was een stoplicht, maar wij hebben er drie extra verdiepingsvragen bij gedaan, namelijk de buslijn, voetgangers en een geluidsfunctie. 

# Inhoud
We hebben in het grote stoplicht, waarin de buslijnfunctie, de voetgangersfunctie én de geluidsfunctie zitten, vijf lampjes die naast rood ook oranje worden. Vier lampjes zijn voor de auto's waarvan twee van die vier ook wordt gebruikt voor de buslijn. Nog een lampje in het midden is voor alle voetgangers.

## Grote stoplicht
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/Screenshot%202019-03-01%20at%2012.01.08.png)
Dit is de pinout van ons grote stoplicht. Om het goed door te laten lopen is het stoplicht 1 seconde op groen en daarna op oranje en dan rood. Dit kan wel worden aangepast door heel makkelijk de delay aan te passen. Je kan met de schakelaars onderin weten of er een auto staat of niet. Het systeem weet of er een bus staat als de schakelaar onderin aan staat. Als er een bus staat krijgt deze voorrang en wordt er zo snel mogelijk geschakeld naar de buslijn. Als er op de knop van de voetgangers wordt gedrukt, worden de voetgangers meegenomen in de rotatie. Als de voetgangers aan de beurt zijn, gaat het tikken tot de voetgangers op rood staan. 

bij de voetgangers hebben we een interrupt gebruikt zoals je kan zien hieronder:
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/code/Alles%20interrupt.png)
door deze interrupt kunnen we het programma heel kort pauzeren om zo een variable op 1 (HIGH) te zetten, zodat we die later in het programma kunen herkennen dat de knop ingedrukt is geweest. zo hoef je dus als voetganger niet de knop de heletijd ingedrukt te houden todat je aan de beurt bent. we zouden dit ook op een andere manier hebben kunnen doen maar dat had veel meer codering gekost, nu konden we de code een stukje korter houden.

## Voetgangers
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/Voetgangers%20v2.png)
Dit is de pinout van alleen de voetgangers. De rechter lampjes zijn de voetgangers. Als de schakelaar van de voetgangers aan staat, weet het systeem dat er voetgangers zijn die over willen steken en neemt het stoplicht van de voetgangers mee in de rotatie. 

## Buslijn
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/Buslijn.png)
Dit is de pinout van alleen de buslijn. De rechter twee paar lampjes zijn voor de bussen. Als de schakelaars aan staan, weet het systeem dat er een bus is en dus gaat hij zo snel mogelijk op groen. Als er geen bus is loopt de rotatie gewoon door. 