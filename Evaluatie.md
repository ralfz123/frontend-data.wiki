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

### D3 code
Hoewel ik nog nooit met D3 had gewerkt, vond ik het best moeilijk om er gelijk zo diep op in te gaan. Eerst hield dat mij tegen, omdat ik het best pittig vond. Naarmate ik meer de video's van Curran bekeek, werd het allemaal wat meer duidelijk. Ook ben ik veel meer gaan oefenen op VizHub met D3 code om datavisualisaties te maken. Dat heeft erg geholpen.

Uiteindelijk snap ik nu wat het principe en de kracht van D3 is. Ik vond het ook echt leuk om, achteraf, mijn datavisualisatie te zien werken. Het heeft mij een hoop uren en energie gekost, maar met een werkend eindresultaat als dat geeft dat voor mij een voldaan gevoel.