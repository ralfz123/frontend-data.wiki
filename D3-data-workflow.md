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
Maar hetgeen wat ik nodig had, waren maar een paar variabelen. Het was toen niet nodig om de overige variabelen mee te geven aan de client-side. Vandaar dat ik ervoor gekozen heb om de benodigde variabelen uit de dataset te filteren. Dit heb ik gedaan door middel van [transformeren](https://github.com/ralfz123/functional-programming/wiki/Clean-&-Filter-data#transform-data)(nog niet af). De datastructuur die ik uiteindelijk terugkreeg, was:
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

### Vormen
[imageVanVormen]
### Kleur
[imageVanKleuren]
### Interactie 🔥
[GIFjeVanInteractie]

Code convetie
- modules: ik zou sowieso mijn code willen opdelen in modules, omdat mijn code daardoor veel overzichtelijker wordt en beter leesbaar en begrijpbaar voor een andere developer. Dit is mijn streven voor de toekomst