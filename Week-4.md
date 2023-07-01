## Design Versie 4
Ik heb de huisstijl uiteindelijk toegepast op de schermen die we al hadden gemaakt. Dit is hoe alles er uiteindelijk uit heeft komen te zien.

![geheel-zonder-feedback-v3](https://github.com/brentjeh/meesterproef-2223/assets/94917751/691e951c-8648-4465-a694-432fda177eea)

Ik heb wel een aantal dingen aangepast aan de vorige schermen. Bijvoorbeeld, ik heb het menu omgezet van een hamburger menu die open klapt naar een menu dat onderaan het scherm zat. Ik heb deze keuze gemaakt omdat er niet veel links in het menu hoeven te staan, waardoor de gebruiker gewoon via de homepagina naar de gegevens en statistieken pagina kan navigeren. Verder heb ik de statistieken pagina uitgebreid. Ik heb een staafdiagram gemaakt, maar als team hebben we uiteindelijk besloten deze niet mee te nemen in het ontwerp, aangezien het ons onrealistisch leek om dit met code te realiseren in de tijd die we nog over hadden. Verder heb ik een scherm vormgegeven waarin de gebruiker feedback krijgt op basis van hoe vol zijn regenton zit. Hoe meer water er in de regenton blijft zitten, hoe droger de grond wordt. Wanneer het in het echt regent is regent het ook in de app aan de hand van een animatie.

![feedback-v3](https://github.com/brentjeh/meesterproef-2223/assets/94917751/ea190b95-075e-4a8a-b98a-1153c8a1c6f4)

Dit heb ik samen met Daniel gerealiseerd aan de hand van code. We zijn de regen gif gaan koppelen aan de precipitation sum. Wanneer deze hoger is dan 1mm krijg je de regenanimatie te zien die hierboven ook te zien is. Hieronder zie je de code die we daarvoor hebben gebruikt.

```js
const isRaining = weatherData.daily.precipitation_sum[0] > 1;
```

