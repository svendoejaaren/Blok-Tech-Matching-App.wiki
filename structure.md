# Application Structure

Op het plaatje hieronder kan je zien hoe mijn project is ingedeeld.

![Flow van mijn project](./images/flow.png 'Flow van mijn project')

Mijn project bestaat uit 3 belangrijke bestanden en mappen:

1. server.js
1. view
1. static

In server.js staat al mijn back-end/Node.js code. Hierin worden verschillende packages aangezet die ik nodig heb en informatie verwerkt die vanuit de front-end binnen komen door middel van formulieren. Als alles goed gaat (dit wordt gecheckt in de code) dan wordt de informatie naar de mongodb database gestuurd, die ik voor dit project gebruik. Aangezien mijn feature bestaat uit inloggen en registreren, hoeven alleen dit soort gegevens naar de database gestuurd te worden. In het geval van mijn project zijn dat:

- Gebruikersnaam
- Email
- Wachtwoord

Bij het inloggen wordt vergeleken of de ingevoerde informatie overeen komt met de informatie die in de database staat.

In de 'view' map staan mijn EJS bestanden. Deze zijn te zien in de browser en bevatten HTML code die inlog- en registreerforumulieren laten zien. In deze formulieren kan informatie worden opgeschreven die door de code in 'server.js' worden verwerkt.

Tot slot staat de css van mijn project in de 'static' map. De css is opgedeeld in 2 aparte mappen:

- css
- scss

In dit project maak ik gebruik van sass/scss omdat ik dit wil leren en het nesten van code er duidelijker uitziet dan in normale css. Maar omdat de browser tot nu toe dit niet kan lezen wordt dit omgezet in een css bestand, die de browser wel weer kan lezen. Aangezien dit styling is voor de pagina's is dit meer voor de front-end.

Aangezien ik gebruik maak van maar 4 routes en geen models (ik gebruik geen mongoose), heb ik besloten om niet te werken met mvc. Het overzicht kan zeker handig zijn maar ik weet niet hoe ik hiermee moet werken. Ik wil het overzicht zo simpel mogelijk houden en wat ik tot nu toe heb snap ik.
