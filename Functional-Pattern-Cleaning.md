# Survey Data
Ik vind het vrij moeilijk om al gelijk aan de slag te gaan met het importeren van de Survey data van DV-2, omdat het een hele tijd geleden is dat ik heb gewerkt met JSON bestanden. Na veel onderzoek op internet gedaan te hebben en nagevraagd te hebben bij mijn medestudenten, ben ik er gelukkig wel uitgekomen. 

Mijn beginstappen voor het opschonen van de data zijn eerst heel erg precies kijken wat voor data ik voor ogen heb. Daarna wil ik een keuze maken welke data ik ga gebruiken. Dan zal ik hier een plan voor schrijven en uitwerken.

<!--Tip: https://github.com/ManoukK/functional-programming/wiki/Data-opschonen-->

## Een nieuw array maken (3 methodes)
Ik ben na het college van Laurens op 21/10/2020 zelf aan de slag gegaan met het opschonen van de data.

Er zijn 3 methodes om een nieuw array te maken:

### Methode 1 - Handmatige map

Manier 1 is de 'handmatige map'. Dat is eigenlijk veel code die elke stap duidelijk langsgaat. Dit is vrij toegankelijk voor een beginner, omdat je dan zo stapsgewijs de code schrijft.

```javascript

let kolomNaam = "grootteSlaapkamer" // create a column name that is equal to the question in the survey
let lijstAntwoorden = getAnswersForQuestion(myData, kolomNaam)  // Hoisted invoked function with 2 parameters - myData refers to survey data

function getAnswersForQuestion(answers, question) { 
   let answersForQuestion=[]
   for (answer of answers){ // loop for each of the values of the column name
        answersForQuestion.push(answer[question])
        }
   return answersForQuestion //aray from answers for a specific question
}
```
### Methode 2 - `map()`

Naarmate je meer code-bekwaam bent, kan je de manier 2 toepassen. Dit is de `map` methode. Deze code is een stuk eenvoudiger te schrijven en functioneert eigenlijk hetzelfde als manier 1. 

```javascript
let kolomNaam = "grootteSlaapkamer" 
let lijstAntwoorden = getAnswersForQuestion(myData, kolomNaam)  

function getAnswersForQuestion(answers, question) { 
    return answers.map(answer => answer[question]) 
}
console.log("Grootte van de slaapkamer is:", lijstAntwoorden);
```
#### Output:

<img src="img/FP-grootteSlaapkamer.png" alt="" width=1000px>


Ik zat heel lang te twijfelen welke manier ik nou moest kiezen, maar ik ben toch voor de laatste (`map`) gegaan, omdat ik dat makkelijker schrijven vond omdat het veel minder code is. Overigens is het voor mij als developer als lezer duidelijker te lezen.

### Methode 3 - `map()` zonder `function()`

Een derde manier om `map` te gebruiken is om het _zonder_ functie te schrijven. Dan kan je een variabele aanmaken en daarin `map` gebruiken. Dit heeft precies dezelfde uitkomst als wanneer je map in een functie gebruikt. Vervolgens `console.log` je deze variabele en komt de data in de console in je browser terecht:

```javascript
let kolomNaam = "grootteSlaapkamer" // create a column name that is equal to the question in the survey

const uniqueAnswers = myData.map(answer => answer[kolomNaam])

console.log("Unique answers are:", uniqueAnswers)
```
#### Proces
Ik snap nu veel beter hoe map werkt en hoe je het kunt toepassen en in welke context.

## Filter 

### Before:

<img src="img/FP-alleNamen-before.png" width="1000px">

Ik ben nu bezig met het filteren van alle namen op correcte invoer. Daarmee wil ik zeggen dat alle namen die zijn ingevoerd correct zijn en alle andere antwoorden incorrect. Incorrecte antwoorden luiden als: ```" "```, ``` "-" ```, ``` "/" ```, ```"nvt"``` etc. Op het moment dat iemand niks heeft ingevuld, dan kan dat zijn omdat hij het antwoord niet weet of om een andere reden. In ieder geval, dit soort antwoorden wil ik uit de namenlijst halen, omdat dit geen valide waardes zijn.
Aan de hand van de [video](https://youtu.be/HB1ZC7czKRs?t=949) van Wes Bos (SO naar Wes Bos) over Javascript Array methods, heb ik de methodes ```map``` en ```filter``` gebruikt. Op deze manier maak ik een nieuw array aan met `map` en vervolgens ga ik met `filter` de juiste data eruit 'pikken'.

```javascript
// Filter 'naamAnderGeslacht' in 1 new filtered Array (without incorrect answers)
let anderGeslachtNaam = 'naamAnderGeslacht';
let allNames = myData.map((name) => name[anderGeslachtNaam]); // Makes new Array, of all names
console.log('Alle namen zijn', allNames); // List of ALL names

// This function gives a filtered list of names 
let filteredNames = allNames.filter(function (name) {
	return name != '-' && name != '/' && name != '' && name != 'geen' && name != 'nvt' && name.indexOf(' ') < 1; // https://stackoverflow.com/q/17616624 - Checks if there are 1 or more whitespaces
});
console.log('Gefilterde namen zijn', filteredNames); // List of FILTERED names
```

En dan zie ik ook antwoorden die meer dan 1 woord bevatten. Dit zijn de antwoorden die luiden als `"Weet ik niet"`, `"Geen idee"` etc. Dit zijn dus incorrecte antwoorden, want de vraag is welke naam zou je hebben als je van het andere geslacht zou zijn. Dan wordt er een antwoord verwacht die bestaat uit 1 woord (de naam). Op het moment dat er meerdere woorden gebruikt zijn, zal dit dus geen correct antwoord zijn en daarom wil ik deze antwoorden eruit hebben.

Ik ben bezig geweest met de `filter()` methode, maar ik kwam er niet echt lekker uit. Toen heb ik [Chelsea](https://github.com/chelseadoeleman) gevraagd om mij te helpen en zij kwam met het idee om Regex te gebruiken. Ik was hier totaal niet bekend mee en heb hier onderzoek naar gedaan, maar het is me niet gelukt om Regex toe te passen, omdat ik een snellere en makkelijkere code vond:

```javascript
name.indexOf(' ') < 1
```
Dit stukje code zoekt naar witruimtes in strings en kijkt of er minder dan 1 witruimtes (oftwewel: geen) zijn gebruikt. Op deze manier worden alle incorrecte antwoorden eruit gefilterd en komt er een mooie gefilterde lijst uitzetten.

#### Output:
<img src="img/FP-alleNamen-after.png" width="1000px">


## Complex Cleaning Patroon
Ik heb een complex cleaning patroon geschreven die de waardes van de kolom `naamAnderGeslacht` opschoont. Het gaat hier om namen.

### Stap 1 - Een nieuw array maken
Om een kolom van een dataset op te schonen, heb ik een array nodig met de waardes van die kolom erin. Dat doe ik met de `map()` methode.

###### Code
```javascript
let anderGeslachtNaam = 'naamAnderGeslacht';
let allNames = myData.map((name) => name[anderGeslachtNaam]); // Makes new Array of all names
console.log('(1) Namenlijst', allNames); // List of ALL names
```

###### Output
<img src="img/filter-method.png" width="1000px">

### Stap 2 - Incorrecte namen vervangen met `null`
Er zijn naast correct ingevoerde antwoorden (voornamen) ook antwoorden zoals ```" "```, ``` "-" ```, ``` "/" ```, ```"nvt"``` etc. Hoewel dit incorrect antwoorden zijn, wil ik ze alsnog in de dataset laten staan, omdat het wel een antwoord is. Daarom vervang ik dit antwoord met `null`.


###### Code
```javascript
let checkedNames = allNames.map(function (name) {
	return name == '-'
		? null
		: name == '/'
		? null
		: name == ''
		? null
		: name == 'geen'
		? null
		: name == 'nvt'
		? null
		: name.indexOf(' ') > 0
		? null
		: name;
});
console.log('(2A) Gecorrigeerde namenlijst', checkedNames); // List of ALL names, with 'null' mentioning

```

###### Output
<img src="img/filter-method.png" width="1000px">

Ik kan er ook voor kiezen om deze incorrect antwoorden eruit te filteren. Dat doe ik met behulp van `filter()`. Hier laat ik zien hoe dat dan eruit ziet:

###### Code
```javascript
// Filters out a list of incorrect answers
let filteredNames = allNames.filter(function (name) {
	return (
		name != '-' &&
		name != '/' &&
		name != '' &&
		name != 'geen' &&
		name != 'nvt' &&
		name.indexOf(' ') < 1 // https://stackoverflow.com/q/17616624 - Checks if there are 1 or more whitespaces
	); 
});
console.log('(2B) Namenlijst gefilterd (zonder incorrecte antwoorden)', filteredNames); // List of FILTERED names
```

###### Output
<img src="img/filter-method.png" width="1000px">

<!-- Op het moment dat iemand niks heeft ingevuld, dan kan dat zijn omdat hij het antwoord niet weet of om een andere reden. In ieder geval, dit soort antwoorden wil ik uit de namenlijst halen, omdat dit geen valide waardes zijn. -->

<!-- Aan de hand van de [video](https://youtu.be/HB1ZC7czKRs?t=949) van Wes Bos (SO naar Wes Bos) over Javascript Array methods, heb ik de methodes ```map``` en ```filter``` gebruikt. Op deze manier maak ik een nieuw array aan met `map` en vervolgens ga ik met `filter` de juiste data eruit 'pikken'. -->


### Stap 3 - Eerste letter vervangen door een hoofdletter
Namen horen altijd geschreven te worden met als eerste letter een hoofdletter. Voor dit principe heb ik een herbruikbare functie geschreven die hiervoor zorgt

###### Code
```javascript
let capitalizeNames = checkedNames.map(function (name) {
	return name != null ? name.charAt(0).toUpperCase() + name.slice(1) : name;
})

console.log('(3) Namenlijst met hoofdletter', capitalizeNames) // List of ALL names, with uppercased first letter
```
###### Output
<img src="img/filter-method.png" width="1000px">

# RDW data
## Dataset filteren
Bij de data die ik gebruikte voor mijn eigen concept, was het nodig dat het werd gefilterd. Dit versta ik onder cleaning van data, want ik haal de overige datavariabelen weg en ik maak een nieuw array aan met de data die ik nodig heb. Hiervoor heb ik `.map()` gebruikt, omdat ik dat de mooiste en meest begrijpbare manier vond. Er zullen vast ook andere methoden zijn om dit mooier en misschien wel beter te doen, maar dit is een methode die past bij mijn niveau.

### Dataset vòòr het filteren
```
{
 point: {
    lat: 52.21061864,
    lng: 5.17506312
 },
 id: "28008b58-5a03-11ea-8ed4-42010a840fd0",
 status: {
    available: "2",
    charging: "0"
 },
 power: 11040,
 publicaccess: "Public"
}
```
###### Code
```javascript
function filteredDataset(dataDay, dataEve) {
	const cleanDataDay = dataDay.data.map((element) => {
		const object = {};
		object.point = element.point;
		object.status = element.status;

		return object;
	});
```

### Dataset na het filteren
```
{
 point: {
    lat: 52.21061864,
    lng: 5.17506312
},
 status: {
    available: "2",
    charging: "0"
}
```

