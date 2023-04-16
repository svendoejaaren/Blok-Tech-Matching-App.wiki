# Client-side Component

Zoals eerder besproken ben ik bezig geweest met een component maken waarbij je in een aantal stappen door een registratieformulier heen kan gaan. Hoewel deze component niet direct bij mijn individuele feature hoort, heb ik dat wel als inspiratie behouden bij sommige onderdelen.

## Onderzoek

Als eerst ben ik begonnen met uitzoeken hoe ik de plaatjes van vecht type pokemon van de PokeAPI in mijn browser kon laten zien. Ik heb dat voor elkaar gekregen dankzij [deze tutorial](https://www.youtube.com/watch?v=T-VQUKeSU1w). Vervolgens ben ik gaan kijken hoe ik een multi-step registratieformulier kan maken met HTML, CSS en Javascript. Na wat zoeken kwam ik [deze tutorial](https://www.youtube.com/watch?v=fitzRoZjK24) tegen die een simpel uitziend formulier had dus die ben ik gaan volgen. Het is gelukt om een multi-step formulier te maken (wat ik later zal laten zien) maar de code die in deze tutorial werd gebruikt was grotendeels in ES5 Javascript (met 'var' en '.onclick()') dus moest ik dit omzetten naar ES6 Javascript (door gebruik van 'const' en 'let' in plaats van 'var' en '.addEventListener('click', ...)' in plaats van .onclick()).

Vervolgens ben ik het formulier wat meer gaan stijlen. Na wat onderzoek te hebben gedaan kwam ik dit plaatje tegen van [londonimageinstitute](https://londonimageinstitute.com/how-to-empower-yourself-with-color-psychology/):

![Kleuren uitleg](./images/colors.jpg 'Kleuren uitleg')

Hierop staat dat de kleur rood voor kracht staat. Aangezien deze component inspiratie haalt uit mijn matching feature over fitness, heb ik die kleur gekozen als primaire kleur. Vervolgens heb ik op [mycolor.space](https://mycolor.space/) gezocht naar een leuk kleurenpalette en heb ik voor deze gekozen:

![Kleurenpalette](./images/palette.png 'Kleurenpalette')

## Resultaat

Door dit te combineren met wat ik heb gemaakt met behulp van de tutorials, heb ik dit gemaakt:

![Registreren eerste stap](./images/component1.png 'Registreren eerste stap')

![Registreren tweede stap](./images/component2.png 'Registreren tweede stap')

![Registreren derde stap](./images/api-in-component.png 'Registreren derde stap')

Dit formulier bestaat uit 3 stappen en je kan door deze stappen navigeren met de 'Volgende' en 'Vorige' knoppen. De 3 rondjes onderaan veranderen van kleur om aan te geven bij welke stap je nu bent. De styling is gedaan door middel van CSS en het navigeren en het juiste gekleurde rondje aangeven is gedaan met Javascript. Op het laatste plaatje kan je een keuze maken welk niveau je bent wat betreft het trainen van benen. Dit wordt weergegeven door middel van plaatjes van Pokemon gefetched vanuit de PokeAPI, wat in Javascript wordt gedaan. De plaatjes zijn gekozen op basis van de grootte van hun benen. Vandaar de verschillende levels. Deze plaatjes staan op 2 checkboxen die je gekozen niveau aangeven zodra je erop klikt:

![Niveau gekozen](./images/clicked.png 'Niveau gekozen')

Dit wordt in CSS gedaan. Ik wilde dit eerst doen met radiobuttons aangezien je daar maar 1 tegelijk kan aanklikken, maar ik kreeg problemen met de manier hoe ik de elementen in HTML heb gezet. Beide radiobuttons waren tegelijk aangeklikt en ik kon er niet achterkomen hoe ik ze uitzet, zonder mijn HTML veel om te gooien. Hierdoor had ik besloten om dit uiteindelijk met checkboxes te doen. Dit heb ik gedaan met behulp van [deze tutorial](https://www.youtube.com/watch?v=UShd9wHTR-o).

Tot slot is de 'Volgende' knop van tekst veranderd bij de laatste stap naar 'Registreer' (door middel van Javascript). Als je op deze knop klikt ben je "geregistreerd" en krijg je deze pagina te zien:

![Welkompagina](./images/welkom.png 'Welkompagina')

## Progressive enhancement/Graceful degradation

Daarna ben ik gaan kijken hoe ik progressive enhancement hierin kon integreren, of in dit geval graceful degradation. Dit heb ik gedaan door Javascript uit te schakelen en te kijken hoe mijn formulier er dan uitzag en of het nog werkt. Het werkt hetzelfde als zonder Javascript alleen staat alles nu onder elkaar. Ik heb toen, met behulp van CSS, ruimte gecreëerd tussen de verschillende secties (stappen). Ook heb ik de tekst van de 'Volgende' knop veranderd naar 'Registreren', aangezien je niet meer naar een volgende scherm gaat voor de volgende stap. Tot slot heb ik de plaatjes van de pokemon gedownload en deze in image tags in de HTML gezet, zodat ze nog steeds zichtbaar zijn als Javascript is uitgeschakeld. Dit en de tekst op de knop wordt in Javascript zo bewerkt zodat deze er niet dubbel op staan wanneer Javascript aanstaat. Het resultaat hiervan ziet er zo uit:

![Formulier zonder Javascript](./images/no-js.png 'Formulier zonder Javascript')

Ik heb nog geprobeerd om de rondjes en de vorige knop weg te halen maar dat lukte me niet zonder mijn CSS en Javascript teveel aan te passen. En aangezien ze niks kapot maken is het prima.

Toen moest ik kijken of het formulier nog steeds werkt als ook CSS is uitgeschakeld. Dit is gelukkig het geval. Het ziet er dan zo uit:

![Formulier zonder Javascript en CSS](./images/no-css.png 'Formulier met alleen HTML')

Ik heb dit ook allemaal getest in Chrome en Safari en daar werkt het hetzelfde als op Firefox en ziet het er allemaal ook hetzelfde uit, alleen werkt bij Chrome de hover functie niet bij het selecteren van je niveau omdat het formulier ontwikkeld is voor mobiel en de hover functie niet werkt als Chrome in de mobiele weergave staat. In mijn ogen niet echt een probleem maar het viel mij op. Het formulier werkt dan nog steeds.

De plaatjes die ik heb laten zien van mijn multi-step registratiepagina is het eindresultaat van mijn front-end component.
