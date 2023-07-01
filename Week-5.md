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

Hieronder staat een functie genaamd 'nextFieldset' die wordt uitgevoerd wanneer er op de volgende knop wordt geklikt. Deze functie controleert of er een volgend fieldset is en roept vervolgens de showFieldset-functie aan om het volgende fieldset weer te geven. 'if (currentFieldsetIndex < fieldsets.length - 1) { ... }' controleert of de huidige fieldsetindex kleiner is dan de totale lengte van fieldsets. Dit zorgt ervoor dat de volgende knop alleen werkt als er een volgend fieldset is. 'const isFormValid = validateForm();' roept de functie validateForm aan en slaat het resultaat op in de constante isFormValid. Deze functie controleert of het huidige formulier geldige gegevens bevat. 'currentFieldsetIndex++; showFieldset(currentFieldsetIndex); updateProgress();' verhoogt de waarde van currentFieldsetIndex, roept de showFieldset-functie aan om het volgende fieldset weer te geven en roept vervolgens de updateProgress-functie aan om de voortgangsbalk bij te werken. '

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

Hieronder staat een functie genaamd 'previousFieldset' die wordt uitgevoerd wanneer er op de vorige knop wordt geklikt. Deze functie controleert of er een vorig fieldset is en roept vervolgens de showFieldset-functie aan om het vorige fieldset weer te geven. 'if (currentFieldsetIndex > 0) { ... }' controleert of de huidige fieldsetindex groter is dan 0. Dit zorgt ervoor dat de terugknop alleen werkt als er een vorig fieldset is. 

```js
function previousFieldset() {
    if (currentFieldsetIndex > 0) {
        currentFieldsetIndex--;
        showFieldset(currentFieldsetIndex);
        updateProgress();
    }
}
```

'const volgendeButtons = document.querySelectorAll('.volgende-button');' selecteert alle elementen met de klasse 'volgende-button' op de pagina en slaat ze op in de constante 'volgendeButtons'. 'volgendeButtons.forEach((button) => { ... })' voegt een event listener toe aan elk element in volgendeButtons. De event listener reageert op een klik op de knop en roept de functie nextFieldset aan. 'const terugButtons = document.querySelectorAll('.terug-button');' selecteert alle elementen met de klasse 'terug-button' op de pagina en slaat ze op in de constante terugButtons. 'terugButtons.forEach((button) => { ... })' voegt een event listener toe aan elk element in terugButtons. De event listener reageert op een klik op de knop en roept de functie previousFieldset aan. 'const rondAfButton = document.getElementById('rondaf-button');' selecteert het element met de id 'rondaf-button' en slaat het op in de constante rondAfButton. 'if (rondAfButton) { ... }' controleert of rondAfButton een waarde heeft. Dit zorgt ervoor dat de code binnen de blokhaak alleen wordt uitgevoerd als er een element is gevonden met de id 'rondaf-button'. 'rondAfButton.addEventListener('click', function(event) { ... })' voegt een event listener toe aan het element met de id 'rondaf-button'. De event listener reageert op een klik op de knop en voert de meegeleverde callback-functie uit. 'const isFormValid = validateForm();' roept de functie validateForm aan en slaat het resultaat op in de constante isFormValid. Deze functie controleert of het huidige formulier geldige gegevens bevat. 'if (!isFormValid) { ... }' controleert of het formulier ongeldige gegevens bevat. Als dat het geval is, wordt het standaardgedrag van de knop voorkomen en wordt de functie beëindigd.

```js
const volgendeButtons = document.querySelectorAll('.volgende-button');
    volgendeButtons.forEach((button) => {
    button.addEventListener('click', function(event) {
        event.preventDefault();
        nextFieldset();
    });
});

const terugButtons = document.querySelectorAll('.terug-button');
    terugButtons.forEach((button) => {
    button.addEventListener('click', function(event) {
        event.preventDefault();
        previousFieldset();
    });
});

const rondAfButton = document.getElementById('rondaf-button');
if (rondAfButton) {
  rondAfButton.addEventListener('click', function(event) {
  const isFormValid = validateForm();

  if (!isFormValid) {
    event.preventDefault();
    return; 
  }
});
}
```

Hieronder staat een functie genaamd 'validateForm' die wordt gebruikt om het huidige fieldset te valideren. De functie controleert of alle invoervelden zijn ingevuld en retourneert een boolean-waarde die aangeeft of het formulier geldig is.

```js
function validateForm() {
    const currentFieldset = fieldsets[currentFieldsetIndex];
    const inputs = currentFieldset.querySelectorAll('input');
    const errorMessages = currentFieldset.querySelectorAll('.error-message');
    let isValid = true;
    
    for (let i = 0; i < inputs.length; i++) {
      if (inputs[i].value === '') {
        errorMessages[i].textContent = 'Dit veld moet worden ingevuld';
        isValid = false;
      } else {
        errorMessages[i].textContent = '';
      }
    }
    
    return isValid;
  }
```

Aan de hand van Roberts feedback heb ik de code ingekort.

## Feedback van SPATwater op ons eindproduct en teamwerking
Dit team heeft in korte tijd een goed werkend product afgeleverd en de verwachtingen (bovengemiddeld) waargemaakt. Feedback werd goed meegenomen en er is in het product veel aandacht geweest voor verlangd design. Er zitten in het product wel verbeterpunten om tot een eindproduct te komen, maar de core-functionaliteit werkt grotendeels. Alleen het aanpassen van gegevens werkt nog niet optimaal, wat wel core-functionaliteit werd geacht, zoals de grootte van de regenton. Desondanks heeft het team bovengemiddeld gepresteerd en een product afgeleverd waar we als opdrachtgever verder mee kunnen om te voldoen aan de vragen van onze klanten. Het design en animaties sloten aan bij onze wens. Heel erg bedankt team! We zijn erg tevreden.