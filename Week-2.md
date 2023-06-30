## Design Versie 2
Ik heb voorgesteld een onboarding toe te voegen aan het design, zodat de gebruiker een introductie krijgt tot de app en zodat de gebruiker meteen informatie kan invullen over zijn of haar regenton. Hiervoor heb ik het volgende design gemaakt. 

![onboarding-geheel](https://github.com/brentjeh/meesterproef-2223/assets/94917751/a5d86578-232c-479d-a729-a12596a11883)

Daarnaast heb ik nog een pagina toegevoegd waarin gebruikers de feedback krijgen wanneer ze nog geen regenton hebben geïmplementeerd.

## Onboarding in code
Ik heb ook de taak op me genomen om de onboarding the maken. Hier heb ik een begin voor gemaakt in HTML. Ik heb hiervoor eerst een structuur geschetst.

![fieldset-inclusief-uitleg](https://github.com/brentjeh/meesterproef-2223/assets/94917751/bafd0e69-c3c3-47d6-acc8-7492a44139ed)
![fieldset-inclusief-input](https://github.com/brentjeh/meesterproef-2223/assets/94917751/b94452cc-871d-4087-b493-1208d8e189cc)

Daarna ben ik de structuur om gaan zetten tot HTML code. Dit is hoe een fieldset voor de eerste twee schermen in het onboarding proces er uit kwamen te zien. Tijdens het maken van de HTML leek het mij ook een leuk idee om een plaatje toe te voegen aan de eerste twee stappen, om de pagina minder saai te maken en om de uitleg iets visueler te maken voor de gebruiker. Het enige verschil tussen de tweede en eerste pagina van de onboarding is dat de eerste pagina alleen een volgende button heeft, met de logische reden dat de terug button in de eerste pagina gewoon niet nodig is.

```js
<fieldset id="fieldset1">
                    <div class="heading-text">
                        <h1>bRAIN</h1>
                        <img src="./images/onboarding-image-1.jpg">
                    </div>
                    <div class="text-button-progress">
                        <h2>Welkom</h2>
                        <label for="volgende">Welkom bij bRAIN! Dit is een app waarin je makkelijk kan zien wanneer je regenton vol raakt. De app geeft je een tijdige waarschuwing wanneer dit gebeurt.</label>
                        <button class="volgende-button" id="fieldset1-volgende-button">Volgende</button>
                        <div class="progress">
                            <div class="stap"></div>
                            <div class="stap"></div>
                            <div class="stap"></div>
                            <div class="stap"></div>
                            <div class="stap"></div>
                        </div>
                    </div>
                </fieldset>
```

Dit is hoe een fieldset voor de laatste drie schermen in het onboarding proces er uit kwamen te zien. 

```js
<fieldset id="fieldset4">
                    <div class="heading-text">
                        <h1>bRAIN</h1>
                        <p>Om uit te rekenen hoeveel water er per dag ongeveer in jouw regenton terechtkomt, hebben we wat informatie van je nodig.</p>
                    </div>
                    <div class="text-label">
                        <label for="boardingDak">Hoe groot is je dak in m²?</label>
                        <input type="number" id="boardingDak" name="boardingDak" required>
                        <span class="error-message"></span>
                    </div>
                    <div class="button-progress">
                        <div class="buttons">
                            <button class="terug-button" id="fieldset4-terug-button">Terug</button>
                            <button class="volgende-button" id="fieldset4-volgende-button">Volgende</button>
                        </div>
                        <div class="progress">
                            <div class="stap"></div>
                            <div class="stap"></div>
                            <div class="stap"></div>
                            <div class="stap"></div>
                            <div class="stap"></div>
                        </div>
                    </div>
                </fieldset>
```