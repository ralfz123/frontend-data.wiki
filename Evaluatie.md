## Wat heb ik geleerd?
### Functie parameters
Al die CMD-jaren heb ik nooit begrepen hoe parameters in een `function()` werken, maar nu snap ik dat eindelijk. Ik denk dat dat komt, doordat ik de hele tijd bezig ben geweest met het maken van functies en data mee te geven. Bij een andere functie moet je die data weer opvangen, maar soms wil je er dan een normalere naam aan geven. Bijvoorbeeld:
```javascript
	function filterData {
            
            ...
        
        
        
            dots(combinedData[0]);
        });

	function dots (dotData) {
		const g = d3.select('g')
        ...
}
```

Hier roep ik in de eerste functie `filterData` de functie `dots` aan en geef ik als parameter `combinedData[0]` mee. In de `function dots (dotData)` zit een parameter `dotData`. Onder water werkt deze parameter als volgt:
1. De functie waar de parameter in zit wacht tot hij wordt aangeroepen - `dots(combinedData[0])`
2. Dan ziet de functie dat de aanroeping een parameter bevat - `combinedData[0]`
3. De functie met als parameter `dotData` gaat aan de slag met de content die in de parameter `combinedData[0]` zit. Hij gaat hiermee verder als `dotData`.

***

- Hoe vond ik het gaan?
- Hoe heb ik het ervaren?
- Wat ging goed?
- Wat ging slecht?
- Wat kan ik de volgende keer beter doen?