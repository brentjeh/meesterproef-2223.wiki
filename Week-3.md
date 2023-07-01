## Design Versie 3
In deze versie van het design ben ik vooral gaan focussen op de look en feel van het ontwerp. We hebben gemerkt dat de opdrachtgever dacht dat het design nog iets te lo-fi was. Vandaar dat ik heb besloten om de hele huisstijl om te gooien. Ik heb hiervoor eerst een kleine style guide gemaakt, waarin de opdrachtgever kan zien welke fonts we hebben gebruikt, hoe de knoppen eruit zien, een vers design van de regenton, de kleuren en een eventueel logo.

![huisstijl](https://github.com/brentjeh/meesterproef-2223/assets/94917751/ca4b243c-4d9e-4f77-93a4-1b2068e68118)

Aan de hand van deze huisstijl ben ik aan het redesign van de onboarding gaan werken. Ik heb hierbij ook een scherm toegevoegd waarin de gebruiker kan selecteren wat voor dak hij of zij in bezit heeft, aangezien dit veel invloed heeft op hoeveel water er terecht komt in de regenton. Dit is hoe de onboarding er nu is uit komen zien:

![onboarding-v3](https://github.com/brentjeh/meesterproef-2223/assets/94917751/850cfba6-5326-419a-aea0-81d41b7d8e76)

## Onboarding in code

Na het redesignen van de onboarding ben ik meteen aan de slag gegaan met de CSS inplaats van dat ik eerst de eerste versie van het design ging vormgeven met CSS. Dit is hoe de CSS er uiteindelijk uit kwam te zien:

```css
.onboarding {
    width: 85vw;
    margin: auto;
}

fieldset {
    position: relative;
    border: none;
}

#fieldset1, #fieldset2 {
    height: 100vh;
    display: grid;
    grid-template-rows: auto auto;
    align-content: space-between;
}

#fieldset1 .text-button-progress, #fieldset2 .text-button-progress {
    display: grid;
    grid-gap: 1.5em;
}

#fieldset3, #fieldset4, #fieldset5, #fieldset6 {
    height: 100vh;
    display: grid;
    grid-template-rows: auto 1fr auto;
    align-content: space-between;
}

fieldset h1 {
    color: var(--dark-blue);
    font-family: 'Bree Serif', serif;
    font-size: 3em;
    font-weight: 400;
    text-align: center;
}

fieldset img {
    width: 100vw;
}

fieldset .volgende-button {
    background-color: var(#3498DB);
}

h2 {
    padding: 1em;
    text-align: center;
}

fieldset h2 {
    text-align: left;
    color: var(--dark-blue);
    font-family: 'Bree Serif', serif;
    font-size: 2em;
    font-weight: 400;
    padding: 0;
}

fieldset label {
    color: var(--dark-blue);
    font-family: var(--open-sans);
    font-size: 1.2em;
    font-weight: 400;
    line-height: 1.4;
}

fieldset p {
    color: var(--dark-blue);
    font-family: var(--open-sans);
    font-size: 1.2em;
    font-weight: 400;
}

fieldset img {
    width: 100%;
}

fieldset .button-progress {
    display: grid;
    grid-template-rows: 1fr 1fr;
    width: 100%;
    grid-gap: 1.5em;
}

fieldset .buttons {
    width: 100%;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    grid-column-gap: 0.5em;
}

fieldset .terug-button {
    color: var(--green);
    font-family: 'Bree Serif', serif;
    font-size: 1.4em;
    background-color: var(--white);
    border: solid 2px var(--green);
    border-radius: 20em;
    width: 100%;
    height: 3em;
}

fieldset .volgende-button {
    color: var(--white);
    font-family: 'Bree Serif', serif;
    font-size: 1.4em;
    background: linear-gradient(var(--green), var(--darker-green));
    border: none;
    border-radius: 20em;
    width: 100%;
    height: 3em;
}

fieldset .rondaf-button {
    color: var(--white);
    font-family: 'Bree Serif', serif;
    font-size: 1.4em;
    background: linear-gradient(var(--green), var(--darker-green));
    border: none;
    border-radius: 20em;
    width: 100%;
    height: 3em;
}

fieldset .progress {
    display: grid;
    place-items: center;
    grid-template-columns: repeat(5, 1fr);
    width: 60vw;
    height: 4em;
    margin: auto;
}

fieldset input {
    font-family: 'Bree Serif', serif;
    width: 100%;
    font-size: 1.4em;
    border-radius: 0.6em;
    border: none;
    margin-top: 0.4em;
    padding: 0.8em;
    background-color: var(--grey);
    color: var(--green);
}

fieldset input:focus {
    border: none;
    outline: none;
}

label[for=boardingDak], label[for=boardingPijpen], label[for=boardingTonnen], label[for=soort-dak] {
    font-family: 'Bree Serif', serif;
    font-size: 1.4em;
}


#fieldset3 .text-label {
    width: 100%;
}

#fieldset3 .label[for=soort-dak] {
    color: var(--dark-blue);
    font-family: 'Bree Serif', serif;
    font-size: 2em;
    font-weight: 400;
    padding: 0;
}

#fieldset3 .text-label .soort-dak {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    grid-gap: 0.5em;
    margin-top: 0.4em;
}

#fieldset3 .plat {
    grid-column: span 2;
    text-align: center;
}

fieldset .punt, .schuin, .plat {
    display: grid;
    justify-content: center;
    align-items: center;
    background-color: var(--grey);
    border-radius: 0.5em;
    padding: 1em;
    width: 100%;
    height: 10em;
}

label[for=punt], label[for=schuin], label[for=plat] {
    text-align: center;
}

label[for=punt] img, label[for=schuin] img, label[for=plat] img {
    margin-bottom: 0.4em;
}

fieldset .punt input[type="radio"], .schuin input[type="radio"], .plat input[type="radio"] {
    display: none;
}

fieldset .punt:has(input[type="radio"]:checked), .schuin:has(input[type="radio"]:checked), .plat:has(input[type="radio"]:checked) {
    background-color: #e0e0e0;
}

#fieldset2, #fieldset3, #fieldset4, #fieldset5, #fieldset6 {
    display: none;
}
```

## Code review met Joost
Omdat ik vooral nog bezig was met het design van de applicatie, gaf Joost dringend het advies om de code in te gaan duiken.

## Design review review met Vasilis
Vasilis leek erg tevreden met het design. Eigenlijk was er in voor dit deel in het proces niet heel veel feedback gegeven.