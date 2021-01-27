## Inhoud
- [Cleaning/Fitering](https://github.com/ralfz123/frontend-data/wiki/Functional-Pattern-Cleaning-Filtering) van data

- 👉 [Transformeren](https://github.com/ralfz123/frontend-data/wiki/Functional-Pattern-Transformeren) van data 👈

- [Verzamelen](https://github.com/ralfz123/frontend-data/wiki/Verzamelen-data) van data
***

## Transformeren van de data
Na een gesprek op 23/10/2020 te hebben gehad met Laurens, ben ik erachter gekomen dat het handiger is om **niet** de incorrecte antwoorden eruit te filteren, maar juist te transformeren naar `null`. De betekenis hiervan is dat dit element moedwillig is weggelaten. De reden dat ik het dus transform en laat staan is omdat ik dan de data-rows behoud. Dat is alleen maar fijn, anders filter ik gelijk de hele data-row weg en dat is zonde. Ik heb het opgelost met de [ternary operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator) en dat bevalt mij erg goed, omdat het lekker overzichtelijk en fijn werken is.

###### Code
```javascript
let filteredNames = allNames.map(function (name) {
	    return name == '-' ? null :
		   name == '/' ? null :
		   name == '' ? null :
		   name == 'geen' ? null :
		   name == 'nvt' ? null :
		   name.indexOf(' ') > 0 ? null :
		   name;
});
```