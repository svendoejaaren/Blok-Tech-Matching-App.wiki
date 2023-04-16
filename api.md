# API's

Een tweede onderdeel die ik moet gebruiken in mijn component is een API. Dit kan een browser API zijn of een API van een bedrijf of website (third party).

## Onderzoek

Voor mijn component wil ik mijn eerste idee van een registratie formulier uitwerken (zie ontwerp). Eerst wilde ik dit ook integreren in mijn matching applicatie en ging dus op zoek naar fitness API's. Ik heb 2 opties gevonden:

-   [Exercises API](https://api-ninjas.com/api/exercises)
-   [Rapid API](https://rapidapi.com/search/fitness)

Alle 2 de opties zijn websites die een overzicht hebben van allerlei API's voor allerlei bedrijfstakken en functies. Hierdoor is een groot overzicht te zien van potentiele API's voor mijn component. Er is alleen 1 probleem: **Je moet of een account aanmaken of betalen:**

![Prijs van API's](./images/prijs.png "Prijs van API's")

![Sign-up voor gebruik](./images/sign-up.png 'Sign-up voor gebruik')

En als ik op Rapid API zoek naar gratis fitness API's krijg ik alleen een aantal COVID-19 API's te zien, die ik niet nodig heb voor mijn component

![COVID 19 API's die ik niet nodig heb](./images/niet-nodig-api.png "COVID 19 API's die ik niet nodig heb")

## Resultaat

Ik wist niet zo goed wat ik moest doen totdat ik een docent de PokeAPI zag gebruiken: Een API die allerlei gegevens van Pokemons heeft. Toen bedacht ik me dat ik via deze API een aantal plaatjes van Pokemon kan gebruiken voor het aangeven van het niveau. Rond deze tijd had ik ook besloten om deze component apart te maken en niet te integreren in de matching applicatie, vandaar dat die daar niet in te zien is.

![PokeAPI](./images/pokeapi.png 'PokeAPI')

De pokeAPI werkt door een een bepaalde request te 'fetchen' (een url op halen, wat een browser API is). Vervolgens krijg je dit terug als JSON bestand en met deze data kan je werken. Ik heb dit gedaan met een lijst van alle Pokemon die het 'vecht' type hebben. Alleen kreeg ik een lijst terug van alle namen van deze Pokemon en de url van deze pokemon waar individueel meer informatie over hun in staat. Hierdoor moest ik ook deze url fetchen. Toen kreeg ik informatie over een individuele vecht type Pokemon, waaronder het plaatje. Dit plaatje zet ik vervolgens op het formulier. Dit heb ik 2 keer gedaan voor de 2 verschillende niveau's waar je uit kan kiezen.

![PokeAPI in mijn component](./images/api-in-component.png 'PokeAPI in mijn component')
