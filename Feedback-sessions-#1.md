## Woensdag 3 November ⛅️🌤☀️

Vandaag heb ik de hele dag thuis gewerkt. Ik merkte dat ik me op school toch minder goed kon concentreren en dat ik veel aan het praten was met mijn medestudenten. En dat kon ik nu even niet gebruiken, aangezien ik nog steeds geen API had gevonden die ik wilde gebruiken. Ik besloot te zoeken op makkelijk en gratis te gebruiken Flight API's. Uiteindelijk kwam ik uit op de API van [Schiphol](https://www.schiphol.nl/en/developer-center/page/explore-all-schiphols-apis-in-the-developer-center/). De documentatie bij deze API was goed waardoor ik snel begreep wat ik met API kon doen. Er werd hier ook verteld dat de API paginated was waardoor ik niet alle data van Schiphol in een keer op kon vragen. Ik kon maximaal 50 destinations opvragen. Dit was jammer maar ik besloot alsnog de API te gebruiken. 

Nadat ik mijn API had gevonden besloot ik te kijken hoe ik deze API goed in kon laden. Ik wilde dit het liefst met .fetch omdat dit er het makkelijkst uit zag in Joost zijn college. Ik besloot op Youtube een uitleg video te bekijken over promises, async - await en fetch.  Ik gebruikte deze [video](https://www.youtube.com/watch?v=VmQ6dHvnKIM&t=2597s).

Ik gebruikte code uit deze video en bouwde het om zodat ik data kon ophalen uit mijn Schiphol API. 
```
export const getDestinations = async () => {
  const response = await fetch("https://api.schiphol.nl/public-flights/destinations?page=68",{
    method: "GET",
    headers: {
      Accept: "application/json",
      app_id: "2754d242",
      app_key: "67b1ecc17f4097520677f888b201d009",
      ResourceVersion: "v4",
    }
  });

  const allData = await response.json();
  console.log(allData);
```
Dit lukte en ik besloot daarom verder te werken met Async Await. Ook wilde ik de data in mijn browser kunnen bekijken omdat fetch niet werkt in de terminal. Daarom heb ik alles in een ```const getDestinations``` gezet. Nadat ik mijn data goed had ingeladen wilde ik mij focussen op de steden waar de vliegtuigen vanaf Schiphol naartoe vlogen. Deze bestemming werd op deze manier in de console aangegeven: 
```
0:
city: null
country: "Papua New Guin"
iata: "JAQ"
publicName: {dutch: 'Jacquinot Bay', english: 'Jacquinot Bay'}
```
In dit voorbeeld is te zien dat city null is. Ook word het land een IATA-code en de publicName meegegeven. Omdat veel steden als null werden aangegeven door de API wilde ik een tweede API gebruiken die de coördinaten kon geven van de publicName. Ik kwam erachter dat ik hier een geocoder API voor moest gebruiken. In eerste intantie wilde ik de geocoder API van Google gebruiken, deze bleek alleen betaald te zijn. Daarna vond ik een gratis geocoder genaamd, [LocationIQ](https://locationiq.com). Ik wilde deze API in een andere js module in laden en de array van publicNames (
```
destinations.map(singleData => {
    const publicName = singleData.publicName.english
    publicNameArray.push(publicName)  
  });
```
) daar gebruiken om de locatie te vinden. Dit werkte, ik kon de publicName in de URL zetten om vervolgens de locatie te loggen in de console. Het probleem was alleen dat de publicName meerder zoekresultaten gaf in de console. Ik wist dus niet welk zoekresultaat de juiste was. 

Met dit probleem stopte ik voor vandaag. Ik heb vandaag een mooie inhaalslag gemaakt. Ik weet alleen niet zo goed hoe ik mijn data nog schoner kan maken. Aangezien de data al best schoon is. Ik weet wel dat ik de locatie van de vliegvelden wil hebben. Ik weet alleen niet hoe ik deze ga krijgen. Daar ga ik morgen naar kijken. 