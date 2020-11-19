### Moeilijkheden
#### Filter()
Ik was bezig met het opzetten van de filter functie van beschikbaar/bezet. Ik zat daar een tijd mee te klooien, totdat ik de `.filter()` methode ontdekte. Het is een super slimme functie die de dataset filtert. Dus op het moment dat je een filteroptie (beschikbaar of bezet) aanklikt, moet het een functie aan gaan roepen die ervoor zorgt dat de data die _niet_ bij deze filteroptie horen, eruit worden gehaald. Dat is dus gelukt met deze code:

```javascript
.on("click", function clicking() {
		console.log('clicked')
		updatemap(realData[0])
	  })
	
	
	// Filter the data and make a new array with the filtered data
	function updatemap(data) {
	 const availableValues = data.filter(function(d){ return Number(d.status.available) > 0 })
	 console.log("Filtered values (>0): ", availableValues)
```


#### Toekennen van classes
Ook heb ik het toekennen van classes op verschillende dataplots gedaan mbv D3. Waarom? Omdat de dataplots verschillend moesten worden weergegeven op de kaart. Dat komt door de beschikbaarheid van de laadpalen. Er zijn 2 soorten dataplots: Groen (available) en rood (bezet). Dat is bepaald door de data die in de dataset zit.
De code hiervoor is hieronder weergegeven:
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
