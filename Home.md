## Introductie
Deze week zijn we begonnen met het maken van een herontwerp van ons eerste visitekaartje in Node.

## 🔍 Analyseren
k heb een Workshop Node over het ontwerpen en maken van je visitekaartje met Node gehad. Hier heb ik geleerd hoe ik een visitekaartje kan met door het gebruiken van Node. 

## 🎨 Ontwerpen
Fotos maken en toevoegen

## 🔧 Bouwen
Tijdens de bouwfase heb ik mijn gegevens opgehaald uit de Rest API van http://whois.fdnd.nl/ 

Variabele met de url van de json data
```js
const url = 'https://whois.fdnd.nl/api/v1/member/wesley-schorel' 
const data = await fetch(url).then((response) => response.json())
```

Gegevens die uit de API komen:
```html
<img src="<%= member.avatar %>" alt="Foto van Wesley">
```
```html
<h1><%= member.name %> <%= member.surname %></h1>
<p>"<%= member.bio.html %>"</p>
```

## 🚀 Integreren
Daarna heb ik mijn visitekaartje gepusht naar Github en via cyclic.sh mijn github gekoppelt om zo de juiste repo te selecteren zodat mijn kaartje via cyclic.sh gepubliceerd staat.

## ✅ Testen
Tijdens het testen heb ik mijn html en css getest. Alles verbond op de juiste manier met elkaar in ejs en alles werkte. Ik heb mijn visitekaartje getest op mijn laptop door een server te starten met de terminal. Ik heb tijdens de integratie fase mijn website gepusht naar github en online gezet met cyclic en heb deze getest in de testfase de gegeven link van cyclic.sh werkte.