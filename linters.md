# Linters en formatters

## Linters

Voor dit project moeten we onderzoek doen naar linters en formatters en kijken of we dit kunnen gebruiken in ons project.

Linters zijn programmatjes die je helpen met het opsporen van fouten in je code en aangeven hoe je deze moet oplossen. Ik heb naar deze linters gekeken:

| Linter       | Plus                                                                                                                  | Min                                                                                                                   |
| ------------ | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| ESLint       | Gratis, populair, focus op code kwaliteit, eigen regels toevoegen                                                     | Onduidelijke documentatie, je kan veel instellingen toevoegen en aanpassen waardoor ik het overzicht kwijt raak       |
| Stylelint    | Heeft meer dan 100 regels voor css syntax ingebouwd, aanpasbaar, te gebruiken met SCSS,                               | Lost automatisch problemen op waardoor je zelf niet kan zien waar het fout gaat                                       |
| Markdownlint | zorgt voor consistentie in markdown bestanden omdat meerdere manieren van opmaken mogelijk is, kan eigen regels maken | Geen documentatie ook al staat het op Github, wordt veel gelinkt naar andere pagina's op het internet voor informatie |

Deze keuze is een beetje lastig. Aan de ene kant heb je eslint die lastig te leren is maar wel heel bekend en aanpasbaar is en aan de andere kant heb je stylelint en markdownlint die maar op 1 soort bestand focussen. Markdownlint valt sowieso bij mij af vanwege gebrek aan documentatie en omdat ik, voor mijn gevoel, al consistent ben met mijn opmaak van markdown bestanden.

Stylelint valt ook bij mij af. Ik heb nooit veel problemen gehad met het consistent zijn van mijn syntax in css, tenminste niet zo erg dat er problemen ontstaan en door middel van dit project leer ik ook al meer consistent te zijn. Ook vind ik het niet handig dat problemen al automatisch worden opgelost. Op deze manier kan ik niet kijken en leren wat er eventueel fout gaat.

Dit betekent dat ik ga proberen om ESLint te gebruiken in mijn project. Dit kan moeilijk worden aangezien ik meer bezig ben met coderen dan met uitzoeken hoe dit werkt. Maar deze linter wordt het meest als voorbeeld genoemd door docenten als we het over linters hebben dus hulp is er genoeg als het nodig is.

Tot nu toe heb ik dit in een ESLint bestand staan:

![Mijn ESLint configuratie](./images/eslint.png 'Mijn ESLint configuratie')

## Formatters

Formatters zorgen ervoor dat de opmaak van je code hetzelfde blijft in je bestand. Hierdoor kan het document beter leesbaar worden en raak je hier aan gewend gedurende het project. Het kost je hierdoor ook minder tijd om zelf volgens bepaalde stijlregels te schrijven.

Formatters kunnen op veel dingen letten maar soms kan je ook zelf aangeven waarop gelet moet worden. Een formatter kan onder andere kijken naar de volgende punten:

-   Hoe breed het inspringen is
-   Spaties tussen haakjes ()
-   Wel of geen puntkomma's aan het eind van je code
-   Wel of geen komma's aan het eind van je code
-   Enkele aanhalingstekens '' of dubbele aanhalingstekens ""

Ik heb eerlijke gezegd geen onderzoek gedaan naar verschillende formatters want ik vond dat niet nodig. Ik gebruik al een tijdje de formatter Prettier. Prettier is bekend en wordt hierdoor veel gebruikt. Ook omdat deze meerdere programmeertalen ondersteund. Je kan in Prettier zelf aangeven wat de regels zijn waar Prettier op moet letten en elke keer als je een bestand opslaat, kijkt Prettier naar je code en past de opmaak hiervan aan aan wat er in de regels staat. Dit gebeurd heel snel. Tijdens mijn onderzoek naar linters zag ik op de website van Stylelint staan dat het wordt geadviseerd dat hun linter in samenwerking met Prettier wordt gebruikt. Hierdoor is te zien dat zelfs linters hiermee samenwerken en maakt Prettier in mijn ogen een goede keuze.

Dit zijn de regels die ik gebruik in Prettier:

![Prettier instellingen](./images/prettier.png 'Prettier instellingen')
