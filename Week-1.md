# Project Tech

## Concept

Mijn idee voor de matching app is dat mensen naar trainingspartners kunnen zoeken om samen het onderlichaam (benen, billen, heupen) te trainen in de sportschool. Ik hoor regelmatig vooral mannen hierover klagen dat ze dit niet willen doen dus het leek mij een leuk idee om de drempel hiervoor te verminderen, zodat _never skip legday_ een realiteit word. Ondanks dat ik hier vooral mannen over hoor klagen heb ik besloten dat de app ook te gebruiken is voor vrouwen.

De app kan verschillende functies hebben. De functies die ik heb bedacht zijn:

- Inloggen
- Registreren
- Wachtwoord veranderen
- Voorkeuren opgeven
- Profiel
- Matchen
- Chatten
- Kalender

Ondanks dat ik zoveel functies heb bedacht, hoef ik ze voor dit project niet allemaal alleen uit te werken. Dat is niet de bedoeling. Ik heb daarom besloten om de functies inloggen en registreren te bouwen. In mijn job stories licht ik toe hoe ik dit wil laten zien.

Ook niet geheel onbelangrijk is het geven van een naam aan mijn webapplicatie. De naam van mijn webapplicatie is **Legend**. Ik heb voor deze naam gekozen omdat het een woordspeling is, sinds het trainen van benen nogal zwaar kan zijn (Leg end).

### Job stories

Ik heb 2 job stories bedacht om het inloggen en registreren in mijn matching app toe te lichten. Dit zijn ze:

1. Wanneer een gebruiker een account wilt aanmaken, wil ik duidelijk laten zien wat de app voor gegevens vraagt, zodat de gebruiker een helder beeld heeft van wat hij/zij moet invullen om te registreren
1. Wanneer een gebruiker wilt inloggen, wil ik duidelijk laten zien wat er mis is gegaan (als dat het geval is) zodat de gebruiker weer wat hij/zij aan moet passen

### Requirements list

Vervolgens moet ik mijn job stories gaan opsplitsen in een lijst met eisen die het inloggen en registreren van mijn webapplicatie moet kunnen. Dit zijn ze:

- Gebruikersnaam invullen en opslaan
- E-mail invullen en opslaan
- Wachtwoord invullen en opslaan
- Duidelijke taal en grootte voor leesbaarheid
- Foutmelding nadat gebruiker een knop heeft ingedrukt (als er iets fout is)
- Aangeven waar het fout is gegaan
- Formulieren zijn te navigeren met de 'tab' toets op het toetsenbord
- Formulieren zijn goed leesbaar voor screenreaders

Zoals je kan zien wil ik met deze app ook een focus leggen op accessibility, zodat mensen met een beperking ook goed door deze app (in mijn geval alleen het inloggen en registreren) kunnen navigeren. Dit is niet mijn hoofddoel aangezien mijn functies laten werken het hoofddoel is maar het lijkt me wel belangrijk om aan te werken als ik tijd over heb.

## Onderzoek

Ik heb eerder gezegd dat mensen, en vooral mannen, klagen over het trainen van het onderlichaam in de sportschool, maar waarom is dit zo? Na wat onderzoek te hebben gedaan zijn dit de belangrijkste redenen:

- Het onderlichaam trainen vraagt meer van je lichaam in vergelijking met het bovenlichaam (kan zelfs duizilig worden als je 'te hard' gaat)
- Vanwege bovengenoemde reden kan het herstel langer duren (spierpijn)
- Duurt langer voordat je zichtbaar resultaat ziet
- Benen zijn het vaakst en langst bedekt met kleding, waardoor het lijkt alsof je je onderlichaam voor niks traint
- Grotere kans op een blessure (knieën, rug) als je vorm niet goed is en je meteen te zwaar traint
- Onderlichaam wordt tijdens de training niet zo 'opgepompt' als het bovenlichaam, waardoor ze niet groot lijken

Bronnen:<br>
https://www.dynamicsc.com/blog/3-reasons-why-you-should-never-skip-leg-day<br>
https://www.exercisereviewsite.com/why-does-everyone-hate-leg-day/<br>
https://www.quora.com/Why-do-people-hate-leg-day-at-gyms-so-much

### Andere apps

Hierna moest ik onderzoek doen naar hoe andere fitnessapps hun login- en registreer schermen hebben ontworpen, om hier zelf een idee voor te krijgen. Dit zijn een aantal goeie voorbeelden die ik heb gevonden:

https://dribbble.com/shots/16984102-Login-Sign-In-E-Fitness-Gym-Management-System<br>
https://www.behance.net/gallery/129818567/Gym-App-Fitcare-User-login-UI?tracking_source=search_projects%7CFitness+Screen+login<br>
https://www.pinterest.com/pin/834362268459440071/<br>
https://dribbble.com/shots/14340706-Fitness-App-Onboarding-Mobile-UI-UX-App-Design

## Eerste ontwerp

Na het bedenken van dit idee en het doen van onderzoek heb ik een eerste versie van mijn functies ontworpen. Dit is mijn eerste idee voor de login- en registreerschermen:

![Eerste schetsen van mijn login- en registreerpagina's](./images/schetsen-wireframes.jpg "Eerste schetsen van mijn login- en registreerpagina's")

# Backend

Voor backend moest ik deze week opzoek gaan naar npm packages die handig kunnen zijn voor mijn feature. Na rond gekeken te hebben bij de npm registry ben ik op 3 mogelijke packages uitgekomen:

- Login (https://www.npmjs.com/package/login)
- Bcrypt (https://www.npmjs.com/package/bcrypt?activeTab=readme)
- Passport (https://www.npmjs.com/package/passport)

Na het lezen van Login heb ik besloten om deze niet te gebruiken omdat deze package alleen te gebruiken is met Redis or PostgreSQL. Ik moet voor blok tech MongoDB gebruiken dus dat gaat niet lukken.

Bcrypt is een package die helpt met wachtwoorden 'hashen', oftewel onherkenbaar maken, wat perfect past bij mijn feature.

Passport is een package die helpt bij het vergelijken van de inloggegevens met gegevens die in de database staan, wat ook ideaal is voor mijn feature. Daarom heb ik besloten om te proberen met Bcrypt en Passport te werken in mijn project.

![Bcrypt, Passport en Passport-local geïnstalleerd](./images/dependencies.png "Bcrypt, Passport en Passport-local geïnstalleerd")

Daarnaast moest ik ook kijken naar packages die mijn programmeer ervaring kunnen verbeteren gedurende dit blok. Voor nu heb ik besloten alleen gebruik te maken van de nodemon package omdat ik verder niet goed weet wat handig is.

Nodemon zorgt ervoor dat mijn lokale server automatisch herstart nadat er in mijn code iets is aangepast. Zo hoef ik niet steeds mijn lokale server opnieuw op te starten.

![nodemon geïnstalleerd](./images/devDependencies.png "nodemon geïnstalleerd")

Tot slot moest ik deze week de lokale server opzetten.

![Code van de opgezette lokale server](./images/opzetServer.png "Code van de opgezette lokale server")

![helloWorld tekst](./images/helloWorld.png "helloWorld tekst")

# Frontend 2

Voor Frontend 2 moest ik onderzoeken wat 'progressive enhancement inhoud. Dit is wanneer een website eerst haar belangrijkste inhoud laad op een pagina en daarna extra geleidelijke meer extra's erbij voegt om de pagina op te leuken. Dit gaat ook samen met 'graceful degradation', wanneer een pagina op een website nog steeds een goed uitziende en bruikbare pagina laat zien als bijvoorbeeld de javascript van de pagina uitstaat en dus alleen de html en css te zien is.

Voor mijn feature moet ik hier rekening mee houden. Daarnaast moet ik bedenken wat op de pagina van de feature van mijn webapp wordt gedaan en wat er op de server wordt gedaan:

- Pagina (client-side): kunnen typen, inhoud pagina laten zien, op knop kunnen drukken
- Server (server-side): inhoud van tekstvakken sturen naar de database, inhoud van tekstvakken ophalen vanuit database en vergelijken met de inhoud die is ingetypt

Tot slot is het de bedoeling dat ik voor mijn feature een Web API ga gebruiken. Ik weet nu nog niet wat ik ga gebruiken maar het is nu ook nog niet nodig. Hier kom ik dus later op terug.
