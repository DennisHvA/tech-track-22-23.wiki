## WK Voetbal en/of Eredivisie (voetbal api)

Het was lastig om een api over sport te vinden die gratis was. Toen kwam ik bij de onderstaande api uit en deze blijkt gratis te zijn. Er is een hele website met informatie over de api en het ziet er betrouwbaar uit. Ook is er veel documentatie en het ziet er allemaal erg duidelijk uit. Deze sprong er uit in vergelijking tot andere api's.

* [https://www.api-football.com](https://www.api-football.com)
* [https://rapidapi.com/api-sports/api/api-football](https://rapidapi.com/api-sports/api/api-football)

> Toen ik de api wilde gaan gebruiken bleek het toch niet helemaal gratis te zijn. Je kan maar een x aantal request doen, en als je er meer doet dan komen er kosten bij kijken. Dit vind ik nogal riskant, en voordat ik bij de api key kan moet je credit card gegevens invullen voor als je over de limiet van requests gaat.

Het was erg lastig om een andere api te vinden gratis was, duidelijke documentatie had en er goed uitzag. En bij de api's die dan overbleven waren er veel bij waar je dan maar bij een deel van de data kon. Ik heb gekeken bij bijvoorbeeld de KNVB maar helaas kon ik hier niets vinden, wat ik zelf gek vind omdat het de overheid is. Ook heb ik gekeken bij ESPN (die internationaal veel sport uitzend), maar hier was ook geen goede data te vinden. 

Uiteindelijk heb ik een api gevonden die gratis is. De api is nog goed onderhouden toen ik testte wat de huidige stand van de eredivisie was. De api heeft niet veel documentatie, maar heeft wel alles wat ik denk nodig te hebben. Hij laat de parameters zien die ik nodig heb om de juiste data te vinden. Ook is het erg makkelijk om de data te fetchen doordat er in de site waar de api op staan een tool zit waarmee je een taal kan aanklikken en hij geeft dan alle regels code. Ook zit in de site een tool waar je parameters kan veranderen en hij geeft dan ook een voorbeeld hoe je dit in de code moet doen. Het enige nadeel is dat je maar 100 requests per dag kan doen, maar er komen geen kosten bij als je daar perongeluk overheen gaat. Je kan dan niet bij de api voor die dag. 

* Api: [https://rapidapi.com/GiulianoCrescimbeni/api/football98](https://rapidapi.com/GiulianoCrescimbeni/api/football98)
* Documentatie: [https://docs.google.com/document/d/1jX1O0w-elFlrNrP_x27vK-8pYrasIGAJjm_XjO8luJw/edit](https://docs.google.com/document/d/1jX1O0w-elFlrNrP_x27vK-8pYrasIGAJjm_XjO8luJw/edit)

Code voorbeeld:
```
   {
      "Position": "-",
      "SquadLogo": "https://image-service.onefootball.com/transform?w=21&h=21&dpr=2&image=https%253A%252F%252Fimages.onefootball.com%252Ficons%252Fteams%252F164%252F586.png",
      "Name": "Qatar",
      "Points": "0",
      "Played": "0",
      "Winned": "0",
      "Loosed": "0",
      "Tie": "0",
      "Goal Difference": "0"
    },
```

## Spotify

Ook heb ik gekeken naar de Spotify api. Dit was erg makkelijk te vinden met een duidelijke site en veel documentatie.

* [https://developer.spotify.com](https://developer.spotify.com)