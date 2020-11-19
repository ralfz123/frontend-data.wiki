### Enter-Update-Exit 
Als je aan de slag gaat met D3, is het van cruciaal belang om te weten wat de Enter-Update-Exit methode inhoudt. Dat maakt D3 namelijk zo intelligent en krachtig. We beginnen natuurlijk met een `<div>` die daarbinnen ook een aantal `<div>`'s heeft. Dat ziet er dan zo uit:

###### Voorbeeld code
```html
<!-- Content -->
<div class="wrapper">
  <div></div>
  <div></div>
</div>
```

Dan hebben we ook nog een stuk data, die je wil visualiseren door middel van D3.
De dataset is dan:

```javascript
const data = ['Sjaak', 'Klaas', 'Pieter', 'Harm']
```

Allright, dat was de HTML en de data. Nu willen we D3 erbij betrekken, om deze `<div>`'s te laten vullen met de `data` die we hebben. We selecteren (`.select()`) dus eerst de container die om de `<div>`'s heen zit. In die container zitten 2 `<div>`'s, die willen we juist ook selecteren. Maar dit doen we in 1 keer, want ja , Frontend Developers zijn lui en doen graag zo min mogelijk. Daarom gebruiken we hier `.selectAll('div')`, oftewel: je selecteert alle `<div>`-elementen. Daarna wil je deze elementen vullen met de data. Dat doen we door `.data(data)` te gebruiken. De code ziet er als volgt uit:

```javascript
d3.select('.wrapper')
  .selectAll('div')
  .data(data)
```

Nou oke, dat ging goed. Maar als we nou even goed kijken naar _hoeveel_ `<div>`-elementen we hebben en _hoeveel_ data-elementen, zien we dat er een verschil in aantal is. Er is meer data (4 waardes totaal) aanwezig dan dat er `<div>`'s zijn (2 totaal). We komen nu op een belangrijk aspect aan, die in 2 zinnen te vertellen is:

- Als het aantal data-elementen in het array **hoger** is dan het aantal aanwezige DOM-elementen, dan moeten we **meer** DOM-elementen krijgen.
- Als het aantal aanwezige DOM-elementen **hoger** is dan het aantal data-elementen in het array, dan moeten we de overige DOM-elementen verwijderen.

D3 heeft daar wat op bedacht, zodat dat voor jou gedaan wordt; `.enter()` en `.exit()`


#### .Enter()
Enter() analyseert welke DOM-elementen er allemaal aanwezig zijn en gaat na hoeveel er nog missen, gebaseerd op de data die is ingeladen. De enter() komt terug met een selectie die aangeeft welke elementen nog missen. Door `.append()` erachter te zetten, voegt dat de nodige DOM-elementen toe.

```javascript
d3.select('.wrapper')
  .selectAll('div')
  .data(data)
  .enter()
  .append('div')
```

De nodige `<div>`'s worden aangevuld, de HTML code is nu:
```html
<!-- Toegevoegde <div>'s (totaal: 2) -->
<div class="wrapper">
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

#### .Exit()
Exit komt terug met een exit selectie die aangeeft dat er DOM-elementen verwijderd moeten worden. Hierachter volgt dan `.remove()`.

```javascript
d3.select('.wrapper')
  .selectAll('div')
  .data(data)
  .exit()
  .remove('div')
```

#### Update() + call()
Concept: als ik de filterknoppen aan/uit zet van 'dag' en 'avond', dan update hij de datavisualisatie. [Code volgt nog]