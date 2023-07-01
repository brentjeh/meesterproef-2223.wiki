## Design Versie 4
Ik heb de huisstijl uiteindelijk toegepast op de schermen die we al hadden gemaakt. Dit is hoe alles er uiteindelijk uit heeft komen te zien.

![geheel-zonder-feedback-v3](https://github.com/brentjeh/meesterproef-2223/assets/94917751/691e951c-8648-4465-a694-432fda177eea)

Ik heb wel een aantal dingen aangepast aan de vorige schermen. Bijvoorbeeld, ik heb het menu omgezet van een hamburger menu die open klapt naar een menu dat onderaan het scherm zat. Ik heb deze keuze gemaakt omdat er niet veel links in het menu hoeven te staan, waardoor de gebruiker gewoon via de homepagina naar de gegevens en statistieken pagina kan navigeren. Verder heb ik de statistieken pagina uitgebreid. Ik heb een staafdiagram gemaakt, maar als team hebben we uiteindelijk besloten deze niet mee te nemen in het ontwerp, aangezien het ons onrealistisch leek om dit met code te realiseren in de tijd die we nog over hadden. Verder heb ik een scherm vormgegeven waarin de gebruiker feedback krijgt op basis van hoe vol zijn regenton zit. Hoe meer water er in de regenton blijft zitten, hoe droger de grond wordt. Wanneer het in het echt regent is regent het ook in de app aan de hand van een animatie.

![feedback-v3](https://github.com/brentjeh/meesterproef-2223/assets/94917751/ea190b95-075e-4a8a-b98a-1153c8a1c6f4)

Dit heb ik samen met Daniel gerealiseerd aan de hand van code. We zijn de regen gif gaan koppelen aan de precipitation sum. Wanneer deze hoger is dan 1mm krijg je de regenanimatie te zien die hierboven ook te zien is. Hieronder zie je de code die we daarvoor hebben gebruikt.

```js
const isRaining = weatherData.daily.precipitation_sum[0] > 1;
```

## Onboarding in code
Ik ben daarnaast verder gaan werken aan de code voor de onboarding. Ik heb de HTML en CSS afgerond, dus ik ben begonnen met de JavaScript. JavaScript is altijd een uitdaging voor mij, dus ik wist al dat dit best veel tijd ging kosten. Dit is hoe de code er uit is komen te zien. Belangrijk om te weten is dat ik deze code voor een paar dagen niet kon testen, omdat er nog wat problemen in de JavaScript code van Martijn en Daniel zaten die eerst opgelost moesten worden voordat ik de code kon testen.

```js
const fieldset1 = document.getElementById('fieldset1');
const fieldset2 = document.getElementById('fieldset2');
const fieldset3 = document.getElementById('fieldset3');
const fieldset4 = document.getElementById('fieldset4');
const fieldset5 = document.getElementById('fieldset5');

const fieldset1VolgendeKnop = document.getElementById('fieldset1-volgende-knop');
const fieldset2TerugKnop = document.getElementById('fieldset2-terug-knop');
const fieldset2VolgendeKnop = document.getElementById('fieldset2-volgende-knop');
const fieldset3TerugKnop = document.getElementById('fieldset3-terug-knop');
const fieldset3VolgendeKnop = document.getElementById('fieldset3-volgende-knop');
const fieldset4TerugKnop = document.getElementById('fieldset4-terug-knop');
const fieldset4VolgendeKnop = document.getElementById('fieldset4-volgende-knop');
const fieldset5TerugKnop = document.getElementById('fieldset5-terug-knop');
const fieldset5VolgendeKnop = document.getElementById('fieldset5-volgende-knop');

const fieldsetStap1 = document.getElementById('fieldset-stap1');
const fieldsetStap2 = document.getElementById('fieldset-stap2');
const fieldsetStap3 = document.getElementById('fieldset-stap3');
const fieldsetStap4 = document.getElementById('fieldset-stap4');
const fieldsetStap5 = document.getElementById('fieldset-stap5');

fieldset1VolgendeKnop.addEventListener('click', function(event) {
    event.preventDefault();

    fieldset1.style.display = "none";
    fieldset2.style.display = "block";

    fieldsetStap1.style.width = "0.6em";
    fieldsetStap1.style.height = "0.6em";
    fieldsetStap1.style.backgroundColor = "#EDEDED";
    fieldsetStap2.style.width = "1.2em";
    fieldsetStap2.style.height = "1.2em";
    fieldsetStap2.style.backgroundColor = "#36A734";
});

fieldset2TerugKnop.addEventListener('click', function(event) {
    event.preventDefault();

    fieldset1.style.display = "block";
    fieldset2.style.display = "none";

    fieldsetStap2.style.width = "0.6em";
    fieldsetStap2.style.height = "0.6em";
    fieldsetStap2.style.backgroundColor = "#EDEDED";
    fieldsetStap1.style.width = "1.2em";
    fieldsetStap1.style.height = "1.2em";
    fieldsetStap1.style.backgroundColor = "#36A734";
});

fieldset2VolgendeKnop.addEventListener('click', function(event) {
    event.preventDefault();

    fieldset2.style.display = "none";
    fieldset3.style.display = "block";

    fieldsetStap2.style.width = "0.6em";
    fieldsetStap2.style.height = "0.6em";
    fieldsetStap2.style.backgroundColor = "#EDEDED";
    fieldsetStap3.style.width = "1.2em";
    fieldsetStap3.style.height = "1.2em";
    fieldsetStap3.style.backgroundColor = "#36A734";
});

fieldset3TerugKnop.addEventListener('click', function(event) {
    event.preventDefault();

    fieldset2.style.display = "block";
    fieldset3.style.display = "none";

    fieldsetStap3.style.width = "0.6em";
    fieldsetStap3.style.height = "0.6em";
    fieldsetStap3.style.backgroundColor = "#EDEDED";
    fieldsetStap2.style.width = "1.2em";
    fieldsetStap2.style.height = "1.2em";
    fieldsetStap2.style.backgroundColor = "#36A734";
});

fieldset3VolgendeKnop.addEventListener('click', function(event) {
    event.preventDefault();

    fieldset3.style.display = "none";
    fieldset4.style.display = "block";

    fieldsetStap3.style.width = "0.6em";
    fieldsetStap3.style.height = "0.6em";
    fieldsetStap2.style.backgroundColor = "#EDEDED";
    fieldsetStap4.style.width = "1.2em";
    fieldsetStap4.style.height = "1.2em";
    fieldsetStap4.style.backgroundColor = "#36A734";
});

fieldset4TerugKnop.addEventListener('click', function(event) {
    event.preventDefault();

    fieldset3.style.display = "block";
    fieldset4.style.display = "none";

    fieldsetStap4.style.width = "0.6em";
    fieldsetStap4.style.height = "0.6em";
    fieldsetStap4.style.backgroundColor = "#EDEDED";
    fieldsetStap3.style.width = "1.2em";
    fieldsetStap3.style.height = "1.2em";
    fieldsetStap3.style.backgroundColor = "#36A734";
});

fieldset4VolgendeKnop.addEventListener('click', function(event) {
    event.preventDefault();

    fieldset4.style.display = "none";
    fieldset5.style.display = "block";

    fieldsetStap4.style.width = "0.6em";
    fieldsetStap4.style.height = "0.6em";
    fieldsetStap4.style.backgroundColor = "#EDEDED";
    fieldsetStap5.style.width = "1.2em";
    fieldsetStap5.style.height = "1.2em";
    fieldsetStap5.style.backgroundColor = "#36A734";
});

fieldset5TerugKnop.addEventListener('click', function(event) {
    event.preventDefault();

    fieldset4.style.display = "block";
    fieldset5.style.display = "none";

    fieldsetStap5.style.width = "0.6em";
    fieldsetStap5.style.height = "0.6em";
    fieldsetStap5.style.backgroundColor = "#EDEDED";
    fieldsetStap4.style.width = "1.2em";
    fieldsetStap4.style.height = "1.2em";
    fieldsetStap4.style.backgroundColor = "#36A734";
});
```

## Code review met Robert
Robert vond dat ik prima onderweg was. Ik wist eerst niet waarom de bovenstaande JavaScript code niet werkte, dus ik vroeg wat mogelijk het probleem was. Hierdoor kwam ik erachter dat er een probleem zat in Martijn en Daniels code. Verder kon de bovenstaande code volgens Robert veel korter.

## Design review met Sanne
Omdat we zo goed als aan het einde van het maken van het ontwerp waren, konden we goed feedback krijgen op wat we hadden om te zien waar mogelijke verbeteringen in zaten. Als eerst gaf Sanne mij de feedback om het menu om te zetten naar een hub and spoke menu. Dit houdt in dat het menu onderaan verdwijnt zodra er bijvoorbeeld op de 'gegevens' icoon wordt getikt. In plaats van het menu verschijnt er dan een pijltje linksboven het scherm. Zodra de gebruiker op dit pijltje klikt wordt hij terug gebracht naar de homepagina. De logica achter dit is dat er meer schermruimte vrij komt en omdat het toch niet vaak voorkomt dan de gebruiker van bijvoorbeeld de gegevens pagina naar de statistieken pagina gaat.

![hub-and-spoke](https://github.com/brentjeh/meesterproef-2223/assets/94917751/98e67f26-ac38-4c11-9243-d2b2dab7eb80)

Verder was het belangrijk om na te denken over hoe we het menu implementeren in iOS of Android. Android mobielen hebben namelijk een menu onderaan het scherm staan waarmee de gebruiker terug kan naar een andere pagina. Op iOS staat dit vaak linksboven het scherm in de vorm van een pijl terug. Ook was het handig om na te denken over hoe we gebruiker kunnen helpen met het meten van zijn dak. Nu is het nogal onduidelijk voor de gebruiker hoe hij dat zou moeten doen. Verder was het volgens Sanne niet nodig om in de gegevens pagina de gegevens te kunnen aanpassen, maar dat er een knop onder de gegevens staat die de gebruiker weer terug leid naar de onboarding, waarin hij op deze manier zijn gegevens weer kan aanpassen. Dit was volgens Sanne beter omdat de gebruiker toch haast nooit zijn gegevens gaat veranderen.