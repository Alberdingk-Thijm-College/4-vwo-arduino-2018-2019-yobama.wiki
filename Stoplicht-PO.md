# Inleiding
Welkom op de Wiki informatica PO stoplichten van Wout en Rutger. We hebben drie verschillende stoplichten gemaakt met Arduino. We hebben een stoplicht met voetgangersfunctie, één met buslijnfunctie en één combinatie voetgangersfunctie / buslijnfunctie. De opdracht was één stoplicht voor auto's, maar wij hebben er drie extra verdiepingsvragen bij gedaan, namelijk de buslijnfunctie, de voetgangersfunctie en een geluidsfunctie. 

# Inhoud
We hebben in het grote stoplicht, waarin de buslijnfunctie, de voetgangersfunctie én de geluidsfunctie zitten, vijf lampjes verwerkt die naast rood ook oranje worden. Vier lampjes zijn voor de auto's waarvan twee van die vier ook wordt gebruikt voor de buslijn. Nog een lampje in het midden is voor alle voetgangers.

## Volledig stoplicht
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/Screenshot%202019-03-01%20at%2012.01.08.png)
Dit is de pinout van ons volledige stoplicht. Om het goed door te laten lopen is het stoplicht 1 seconde op groen en daarna op oranje en dan rood. Dit kan wel worden aangepast door heel makkelijk de delay aan te passen. Je kan met de schakelaars onderin laten weten of er een auto staat of niet. Het systeem weet of er een bus staat als de schakelaar onderin aan staat. Als er een bus staat krijgt deze voorrang en wordt er zo snel mogelijk geschakeld naar de buslijn. Als er op de knop van de voetgangers wordt gedrukt, worden de voetgangers meegenomen in de rotatie. Als de voetgangers aan de beurt zijn, gaat het er een geluidje tikken totdat het voetgangerlicht weer op rood staat en de voetgangers dus weer moeten wachten.

Bij de voetgangers van het volledige stoplicht hebben we een interrupt gebruikt zoals je hieronder kunt zien:
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/code/Alles%20interrupt.png)
Door deze interrupt kunnen we het programma heel kort pauzeren om zo een variable op 1 (HIGH) te zetten en dan weer door te gaan met het programma, zodat we later in het programma kunen herkennen dat de knop ingedrukt is geweest door een "if" te gebruiken die checkt of "buttonState" HIGH is. Zo hoef je dus als voetganger niet de knop de hele tijd ingedrukt te houden totdat je aan de beurt bent. We zouden dit ook op een andere manier hebben kunnen doen maar daarvoor was veel meer codering nodig geweest, nu konden we de code een stukje korter houden.

## Voetgangers
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/Voetgangers%20v2.png)
Dit is de pinout van alleen de voetgangers. De rechter lampjes zijn de voetgangers. Als de schakelaar van de voetgangers aan staat, weet het systeem dat er voetgangers zijn die over willen steken en neemt het systeem het stoplicht van de voetgangers mee in de rotatie. 

We hebben hier ook een interrupt gebruikt. Er is wel een verschil: Bij het volledige stoplicht moesten we rekening houden met de bussen, bij deze hoeven we dat niet te doen, hier hoeven we alleen het rondje af te wachten.
Zie plaatje hieronder:
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/code/Voetgangers%20interrupt.png)

## Buslijn
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/Buslijn.png)
Dit is de pinout van alleen de buslijn. De rechter twee paar lampjes zijn voor de bussen. Als de schakelaars aan staan, weet het systeem dat er een bus is en dus gaat het stoplicht zo snel mogelijk op groen voor de busbanen. Als er geen bus is loopt de rotatie gewoon door. 

## Eigen Voids
Bij alle programma's hebben we gebruik gemaakt van eigen gemaakte voids. Hierin kan je een programmaatje maken met een gegeven naam, als je die naam dan gebruikt voert het grote programma, jou programmaatje uit. Zo kan je je code veel overzichtelijker maken dan wanneer je een heleboel codering gebruikt. Stel je wil je code uitbreiden en je gaat dat programmaatje nog een keer gebruiken kan je nu die naam gebruiken. Zoals bijvoorbeeld in al onze programma's zit GL(); staat voor GroenLinks. Met dit ene woord hebben we 8 lijnen aan code beschreven, omdat dit in het begin al hebben gedefinieerd als GL(); Nog een pluspunt is dat je nu makkelijker kan DeBuggen, omdat je makkelijker het probleem kan vinden.

In het plaatje hieronder hebben we de void geschreven en een naam gegeven.
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/code/Alles%20voids.png)

Hier gebruiken we de void. Je kan zien dat dit dus een boel ruimte scheelt en het een stuk overzichtelijker maakt
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/code/Alles%20voids.png)

Hieronder nog even het basis stoplicht
![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-yobama/master/Stoplicht_PO_in/foto's/Kruispunt.png)