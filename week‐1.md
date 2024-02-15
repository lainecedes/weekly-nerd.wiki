# Kilian Valkhof

Kilian Valkhof is een web developer die deel uitmaakt van Elektron en is ook de founder van Polypane, een web browser voor developers om hun websites te bouwen en te verbeteren. Hij heeft al meer dan 20 websites gebouwd and counting

## "Stop using Javascript"

"The rule of least power: choose the least powerful language suitable for a given purpose."

Van alle 3 talen is JS het meest breekbare, dan CSS en HTML. Dit is wel logisch als je veel met progressive enhancement bezig bent.
Met Javascript is het namelijk heel makkelijk om te veel gegevens te gebruiken
Browser makers are listening and are implementing the stuff we built by hand
Once you learn something, you don’t learn it again: Alles wat je bouwt in browser, blijft werken. De functionaliteiten blijven werken maar dat wil niet zeggen dat er betere manieren zijn om dat te bereiken.

Dus als er iets is gebouwd, kan je in de komende jaren in je carriere proberen betere manieren te vinden om dat toe te passen. Hier zijn een paar manieren of methodes die je kan toepassen in plaats van Javascript:

### Custom toggles
Op web heb je een checkbox die je kan gebruiken zodat gebruikers iets kunnen selecteren met hun muis, en op touchscreens heb je switches en toggles.

Maar, je kan veel beter checkboxes gebruiken en dat liever stylen als een toggle met CSS. Dit helpt met de functionaliteit en toegankelijkheid van de browser terwijl het toch bruikbaar is voor je telefoon. Het is veel beter dan dat je een makkelijke fix zoekt op internet waarbij er onnodig JS wordt gebruikt, for example.

Appearance: none
Vorm elementen en afbeeldingen zijn “replaced content”
Houdt in dar je browser je html rendeert en de ruimte vrijhoudt voor dit, en dit vervangt met een input element ( afbeelding los gedownwload en de rest via OS gerenderd)
Betekent dat je input elementen minder stijlbaar zijn.

Dit zorgt er voor dat het werkt zoals het hoort.
:checked
:checked::before

Voor devices met geen muis
Vroeger deden ze outline: none

Nu doen ze focus-visible gebruiken. Dit geldt enkel als je geen muis hebt om het te togen
En dan kan je een outline gebruiken dat dit omlijnd en laat zien dat je het hebt geselecteerd.

Dit kan in Safari, handig voor developers, verschillende toggles maar is geen officiele standaard

### Datalist
Datalists zijn elementen ingebouwd in HTML en een manier om suggesties te geven in de browser voor input.
Als je typt, krijg je automatisch suggesties om in te voeren en je kan nog steeds andere dingen invoeren als het kan
En als je het niet weet kan je een dropdown toevoegen met alle opties waar je uit kan kiezen.

**Color picker**
Input type = color
Als je erop klikt krijg je een kleurenpalet met opties
Browser kan je hele scherm af om kleuren te selecteren en kan niet met Javascript omdat dit niet mag (why?).


`input { color-scheme: dark; }`
Dit geeft de browser een dark mode thema, volgens de selectie van je OS


### In page transitions

Als je op een webpagina zit en met een linkje naar een ander pagina gaat, dat doet ie dan instant en dat kan vervelend zijn.
Dan had je een mooie transitie daarvoor en vroeger deden ze dit met de framework jQuery waar je elementen kon vinden
Maar voor dit moet je ook honderden JS regels gebruiken .. maar kan je vervangen met 1 regel CSS:
`scroll-behaviour: smooth;`
Dit is ook beschikbaar in JS

Springen is vervelend voor veel mensen met bijv evenwichtsproblemen (motion sickness) dus daarvoor kan je een media querie maken
Prefers-reduced-motion: no-preference

### Smooth
Stel als je een fixed header hebt 
Scroll-margin
Dit werkt alleen als er gescrolled word

:Target pseudo class
Fixed kan je niet stijlen en je hebt afhankelijk van de viewport
Dus je kan sticky gebruiken dat je wil blijven tonen terwijl de gebruiker door je pagina scroll

### Carousels en sliders
Scroll-snap api’s in CSS
Hiermee kan je sliders maken die snappen aan de rand van het omliggende element.
Scroll snap type op de parent
Scroll snap align op child

Oh snap video van Adam argyle

### Accordions and modals
Accordion, gebruik je vaak om je pagina te organiseren
Hiervoor heb je details and summary in HTML
Hiermee kan je content opsplitsen en dit overzichtelijker maken
Details bij open zetten om de content alvast open te zetten
Open attribute is live, hij update automatisch de state

Het driehoekje kan je met marker pseudo element personaliseren (misschien iets voor je portfolio!!!!)
En dan met [open] marker kan je de open icon ook toepassen

Je hebt ook een summary:hover voor een hover state en ook om te laten weten dat het een interactief element is .

### <dialog>
(Heeft wel een beetje JS nodig om te te tonen)
Is nieuw element in html wat je kan gebruiken om je gebruiker keuzes te maken in de vorm van een modal
<dialog>
<form method=“dialog”>
<h1>A pretty good dialog</h1>
<button type=“submit”>Close</button>
</form>
</dialog>

<button onclick=“$$(‘dialog’).showModal()”>Show the dialog</button>

Dialog backdrop
Kijk in whatsapp groep

### Container queries
Werkt beetje als media queries maar ipv dat je kijkt naar hoe breed is mn browser is het hoe breed is mijn omliggende element
Container-type
Flex (gebruik unit cqw - container query unit)
En
@container (min-width: px) 
Afhankelijk van de container kan je het ook stylen

### Parent selector :has()
Zoek meer op online
Kan vergelijken met if else javascript

polypane.app/where-is-has/
New css selectors

Stop using JS in the future
Field-sizing
Polypane.app/field-sizing
Input en text area meeschalen 
Zet fixed width om ervoor te zorgen dat het niet zooooooo breed wordt als je bijv typt

### Masonry layout
Grid-template-rows: masonry;

<selectlist>
<option>
Zoek online op
Werkt momenteel in chrome and polypane

Scroll driven animations - Chrome
