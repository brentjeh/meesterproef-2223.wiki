## Onboarding in code
Na dat Martijn en Daniel de stuk code die problemen veroorzaakte voor mijn onboarding code, ben ik de code voor mijn onboarding gaan kunnen testen. Ik werd helaas teleurgesteld want de code werkte niet. Dus ik moest een nieuwe aanpak bedenken.

Eerst ben ik alle fieldsets en stappen binnen de DOM gaan opslaan. 'let currentFieldsetIndex = 0;' initialiseert de variabele currentFieldsetIndex met de waarde 0. Deze variabele houdt bij welk fieldset momenteel wordt weergegeven.

```js
const fieldsets = document.querySelectorAll('fieldset');
const stappen = document.querySelectorAll('.stap');
let currentFieldsetIndex = 0;
```

Hieronder staat een functie genaamd showFieldset die een index als parameter accepteert. Deze functie wordt gebruikt om een specifiek fieldset te tonen op basis van de opgegeven index. 'fieldsets.forEach' voert een forEach-lus uit op de fieldsets-array. Voor elk fieldset wordt de meegeleverde callback-functie uitgevoerd. 'if (i === index) { ... } else { ... }' controleert of de huidige iteratie-index overeenkomt met de opgegeven index. Als dat het geval is, wordt het fieldset weergegeven door de display-eigenschap in te stellen op 'grid' en wordt de currentFieldsetIndex bijgewerkt. Anders wordt het fieldset verborgen door de display-eigenschap in te stellen op 'none'. 'updateProgress()' roept de functie updateProgress aan om de voortgangsbalk bij te werken.

```js
function showFieldset(index) {
    fieldsets.forEach((fieldset, i) => {
        if (i === index) {
        fieldset.style.display = 'grid';
        currentFieldsetIndex = index; 
        } else {
        fieldset.style.display = 'none';
        }
    });

    updateProgress();
}
```

Hieronder staat een functie genaamd 'nextFieldset' die wordt uitgevoerd wanneer er op de volgende knop wordt geklikt. Deze functie controleert of er een volgend fieldset is en roept vervolgens de showFieldset-functie aan om het volgende fieldset weer te geven. 'if (currentFieldsetIndex < fieldsets.length - 1) { ... }' controleert of de huidige fieldsetindex kleiner is dan de totale lengte van fieldsets. Dit zorgt ervoor dat de volgende knop alleen werkt als er een volgend fieldset is.

```js
function nextFieldset() {
    if (currentFieldsetIndex < fieldsets.length - 1) {
      const isFormValid = validateForm(); 
  
      if (isFormValid) {
        currentFieldsetIndex++;
        showFieldset(currentFieldsetIndex);
        updateProgress();
      } 
    }
  } 
```

Aan de hand van Roberts feedback ben ik de code gaan inkorten.