## Introductie
Deze week zijn we begonnen met het maken van een herontwerp van ons eerste visitekaartje in Node.

## Analyseren
k heb een Workshop Node over het ontwerpen en maken van je visitekaartje met Node gehad. Hier heb ik geleerd hoe ik een visitekaartje kan met door het gebruiken van Node. 

## Ontwerpen
Fotos maken en toevoegen

## Bouwen
```js
const url = 'https://whois.fdnd.nl/api/v1/member/wesley-schorel'
const data = await fetch(url).then((response) => response.json())
```

```js
      <h1><%= member.name %> <%= member.surname %></h1>
      <p>"<%= member.bio.html %>"</p>
```

## Integreren
Daarna heb ik mijn visitekaartje gepusht naar Github en via cyclic.sh mijn github gekoppelt om zo de juiste repo te selecteren zodat mijn kaartje via cyclic.sh gepubliceerd staat.

## Testen
Ik heb mijn visitekaartje getest op mijn laptop door een server te starten met de terminal. Ik heb de gegeven link van cyclic.sh getest en alles werkte.