## Filter()
Ik was bezig met het opzetten van de filter functie van beschikbaar/bezet. Ik zat daar een tijd mee te klooien, totdat ik de `.filter()` methode ontdekte. Het is een super slimme functie die de dataset filtert. Dus op het moment dat je een filteroptie (beschikbaar of bezet) aanklikt, moet het een functie aan gaan roepen die ervoor zorgt dat de data die _niet_ bij deze filteroptie horen, eruit worden gehaald. Dat is dus gelukt met deze code:

```javascript
.on("click", function clicking() {
		console.log('clicked')
		updatemap(realData[0])
	  })
	
	// Filter the data and make new array
	function updatemap(data) {
	 const availableValues = data.filter(function(d){ return Number(d.status.available) > 0 })
	 console.log("Filtered values (>0): ", availableValues)
```

## Toekennen van classes dmv D3
Ik wilde verschillende kleuren dataplots laten zien in mijn dataviz, maar ik had geen idee hoe ik dit moest doen. Toen ben ik gaan nadenken, samen met Rowin, over hoe ik dit zal gaan implementeren. Toen kwam ik erachter dat het kon met een functie die bestaat uit if else'jes. 

Omdat ik beschikbare laadpalen **groen** en bezette laadpalen **rood** wilde weergeven, heb ik een if else geschreven in de `.attr` methode van D3 om ze een eigen class mee te geven. Deze if else 'filter' methode filtert de "beschikbare" en "bezette" laadpalen eruit, door ze daarna een (beschrijvende) class mee te geven. Vervolgens geef ik deze classes vorm door middel van CSS.

```javascript
.attr('class', function filter(d) { 
			if (Number(d.status.available) > 0) {
				return 'availableValue'
			} 
			else if (Number(d.status.charging) > 0) {
				return 'chargingValue'
			} 
			else { 
				return 'no-chargingpoint'
			}
		})
```

Achteraf heb ik dit niet meer gebruikt, omdat mijn dataviz issues had met het D3 update pattern en classes. Ik heb dit vervolgens opgelost door filteropties aan te maken en steeds wanneer je op zo'n filteroptie (Beschikbaar/Bezet) drukt, dan wordt een filter-functie aangeroepen die de data filtert (op "Beschikbaar" of "Bezet"). Vervolgens roept hij de update functie aan en levert hij de gefilterde data mee _inclusief_ de **kleur** van de gefilterde data (groen = beschikbaar, rood = bezet). [Hier](https://github.com/ralfz123/frontend-data/wiki/D3-Update#update-pattern-in-mijn-dataviz) kun je zien hoe ik dat gedaan heb en er staat stapsgewijs uitgelegd hoe het werkt.

## Filteren op Overdag en Avond
Ik vond het onwijs lastig om het probleem op te lossen dat als ik na het kiezen van een periode van een dag (overdag/avond) een status (beschikbaar/bezet) koos en daarna een andere periode van een dag koos, dat mijn update pattern dan niet optimaal werkte. 

Deze GIF demonstreert mijn probleem:
<img src="img/interactie.gif" width=800px>

Laurens kwam met het idee om 2 vaste globale variabelen aan te maken. Ik heb nog veel geprobeerd om het probleem op te lossen, maar uiteindelijk is het helaas niet gelukt. Maar dat mag de pret niet bederven, want ik heb wel mijn dataviz voor 90% af zoals ik het wilde.