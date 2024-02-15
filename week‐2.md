# Fenna de Wilde

Creative (front end)  developer
Werkt bij Noorse design studio
Bakken en Baeck
Oud student CMD en minor WEB

Moooi website ff opzoeken
Phantom crypto wallet heeft ze ook zelf gemaakt
Maakt websites dat playful en vriendelijk oogt met veel animaties and interactiviteit

Toegankelijkheid
Niemand geeft er eigenlijk om want het wordt over het hoofd gezien

Phantom en haar accessibility case study
Development Stack

Gebruiken Next.JS met react
Emotion is een css in JS library
Deployen op vercel
Sanity headless CMS
Animaties Framer Motion

Lijstje
Focus state for keyboard gebruikers
Niet iedereen gebruikt muis of touch en hebben beperkingen dus kan je dit toepassen zodat deze mensen de site ook kunnen gebruiken
:focus-visible en geen globale styling maar probeer het per element de definiëren

Aria attributes
Accessible Rich Internet Applications attributes en roles geven aanvullende info
Aria-label geeft label aan beschrijvende tekst voor elementen die geen zichtbare label hebben, handivoor ui elementen zoals buttons met icons of gevallen waarin zichtbare tekst te weinig context geeft
Aria-controls wordt gebruikt arm een bedieningselement t te koppelen aan het element dat het controleert, voor screen readers, meer verbinding begrijpen en meer context bieden 
Aria-expanded geeft de status aan van een element dat kan worden uitgeklapt en ingeklapt zoals een accordion, dropdown menu, hamburgermenu en het schakelt tussen de states true en false
ARIA live
Met js kan je dynamisch dingen veranderen zonder de pagina de herladen, mensen die zien zijn direct zichtbaar maar voor screen readers worden nieuwe berichten niet automatisch voorgelezen, en deze vertelt te screenreader om veranderingen onmiddellijk aan te kondigen
Waardes= off, Polite, Assertive
Aria atomic
Waardes false and true, hoe worden de updates namens screenreader

Toegankelijke carousels
In html:
Carousel moet een role=‘’region’ hebben of semantisch element section
Aria-roledescription=“carousel”
En aria-labelledby of aria-label, hangt ervan af als er een titel beschikbaar is
Titel = area-labelledby
Geen titel - aria-label

Slide= role=“group”
Aria-lable om te laten weten op welke slide je bent
Als slide niet zichtbaar is = aria-hidden=‘true’ aan wrapper en tabindex=‘-1- aan alle childeren die focusable zijn.
En vermijd de list items voor het maken van slides omdat de aantal li items zal overeenkomen met de werkelijke aantal slides

Carousel controls buttons moet een role=‘group’ hebben op de container
Control button die huidige slide laat zien heeft aria-disabled=‘true’

Focus guards en esc key configs
Zorgen ervoor dat gebruikers met keyboard binnen de modal kunnen navigeren zonder per ongelijk weg te klikken
Focus wordt gewoon gelijk naar de close button gestuurd
Dialog modal is een voorbeeld
Als je dat niet kan gebruiken gebruik dan een bpm package gebroken zoals react-focus-lock, react-aria-components

Goede kleurcontrasten
WAI kleurcontrast formule 
1 tot 21
Puur zwart tegen wit heeft contrast van 21:1
Je hebt hiervoor ook een figma plugin
Lighthouse-audit
DevTools in Chrome en Firefox

Lettergroottes
Vermoeide ogen voorkomen minimaal 16 px

Lijnlengtes
Regellengte van 50 tot 75 tekens inclusief spaties, ideaal
Ch (character) unit kan je gebruiken voor de tekst
Dus bijv 50ch is 50 woorden

Alt tekst voor afbeeldingen
Vermijd het zeggen van ‘afbeelding van ‘ in de alt tekst
Goede beschrijving
Seo toevoegen

Correcte semantiek
Juiste HTML elementen

Wat kan je nog meer doen?
Skip to content button
Prefers-reduced-motion
Alle autoplay videos/carousels moeten gepauzeerd worden
Zelf een screenreader gebruiken
