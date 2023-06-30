## Design Versie 2
Ik heb voorgesteld een onboarding toe te voegen aan het design, zodat de gebruiker een introductie krijgt tot de app en zodat de gebruiker meteen informatie kan invullen over zijn of haar regenton. Hiervoor heb ik het volgende design gemaakt. 

![onboarding-geheel](https://github.com/brentjeh/meesterproef-2223/assets/94917751/a5d86578-232c-479d-a729-a12596a11883)

## Onboarding in code
Ik heb ook de taak op me genomen om de onboarding the maken. Hier heb ik een begin voor gemaakt in HTML. Ik heb hiervoor eerst een structuur geschetst.

![fieldset-inclusief-uitleg](https://github.com/brentjeh/meesterproef-2223/assets/94917751/bafd0e69-c3c3-47d6-acc8-7492a44139ed)
![fieldset-inclusief-input](https://github.com/brentjeh/meesterproef-2223/assets/94917751/b94452cc-871d-4087-b493-1208d8e189cc)

Daarna ben ik de structuur om gaan zetten tot HTML code. Dit is hoe een fieldset voor de eerste twee schermen in het onboarding proces er uit kwamen te zien.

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