> Door middel van een goede workflow te hebben en dus niet het wiel steeds opnieuw zelf te willen uitvinden, bespaar je tijd en ruimte voor andere dingen 🤓

### Data structure
Dit was eerst de datastructuur:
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
Maar hetgeen wat ik nodig was, waren maar een paar variabelen, Dus toen heb ik ervoor gekozen om deze variabelen uit de dataset te filteren. Dit heb ik gedaan door middel van [transformeren](https://github.com/ralfz123/functional-programming/wiki/Clean-&-Filter-data#transform-data)(nog niet af) deze datastructuur ervan gemaakt:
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
}
```
### Folder structure
Ik heb hier de folder structure van mijn project. Ik heb de files van de projection in een aparte map gezet, om er voor te zorgen dat de files en mappen overzichtelijk blijven. Hierdoor kan je ook gemakkelijker naar een fout opzoek.

[imageVanFolderStructure]

### Projection
Ik heb de projection van [Rowin](https://github.com/RowinRuizendaal) gebruikt, omdat ik deze erg mooi en bruikbaar vind. Hij is bruikbaar, omdat het stukje interactiviteit, als je op een provincie klikt, erg handig kan zijn binnen mijn concept. Verder vond ik het niet nodig om nogmaals het wiel uit te vinden, dus om tijd te besparen heb ik die van Rowin gebruikt.

[_Bron code_](https://vizhub.com/RowinRuizendaal/a5b317fd87454217b99812661a296022?edit=files&file=index.js&mode=midi)

<img src="img/projection.png" alt="projection" width="500px">

### Vormen
[imageVanVormen]
### Kleur
[imageVanKleuren]
### Interactie 🔥
[GIFjeVanInteractie]

Code convetie
- modules: ik zou sowieso mijn code willen opdelen in modules, omdat mijn code daardoor veel overzichtelijker wordt en beter leesbaar en begrijpbaar voor een andere developer. Dit is mijn streven voor de toekomst