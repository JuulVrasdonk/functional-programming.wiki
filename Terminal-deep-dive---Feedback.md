## Vrijdag 29 Oktober ☀️☀️

De laatste dag van de eerste week. Vandaag wilde ik de data uit de laterGroot vraag opschonen. Ik wist niet zo goed hoe ik hieraan moest beginnen. Robert gaf me de tip om eerst alle data hetzelfde te maken. Dus alles in kleine letters, speciale tekens eruit halen en ervoor zorgen dat bepaalde antwoorden hetzelfde zijn geschreven. Dat deed ik met deze code: 
```
if(typeof data === 'string' && data.length > 1) {
    data =  data.toLowerCase() 
            .substring()
            .replace(/[^\w\s]/gi,'')
            .replaceAll('frontend', 'front-end')
            .replaceAll(
                /code designer|front-ender|webdeveloper  webdesigner/gi, 
                'front-end developer'
                )
            .replaceAll(
                /rijk|succesvol|multimiljonair/gi,
                'welvarend'
            )
            .replace(
                /lead bij een design agency of zelfstandig ondernemer/gi, 
                'ondernemer'
            )
            .replace(
                /geen idee we zien wel hoe het loopt/gi, 
                'geen idee'
            )
            .replace(
                /full time kunnen reizen/gi,
                'reizen'
            )
```
In de eerste versie van de code had ik ```.charAt(0).toUpperCase() + data.slice(1);``` ook in de chain staan. Ik wilde dit gebruiken om alle values weer met een hoofdletter te laten beginnen. Dit werkte niet op een of andere manier. Uiteindelijk zei Robert dat ik het later pas moest returnen. Dit werkte wel. Uiteindelijk was dit mijn hele chain: 
```
let cleanedLaterGroot = datas.map((data) => {
    if(typeof data === 'string' && data.length > 1) {
    data =  data.toLowerCase() 
            .substring()
            .replace(/[^\w\s]/gi,'')
            .replaceAll('frontend', 'front-end')
            .replaceAll(
                /code designer|front-ender|webdeveloper  webdesigner/gi, 
                'front-end developer'
                )
            .replaceAll(
                /rijk|succesvol|multimiljonair/gi,
                'welvarend'
            )
            .replace(
                /lead bij een design agency of zelfstandig ondernemer/gi, 
                'ondernemer'
            )
            .replace(
                /geen idee we zien wel hoe het loopt/gi, 
                'geen idee'
            )
            .replace(
                /full time kunnen reizen/gi,
                'reizen'
            )
    return data.charAt(0).toUpperCase() + data.slice(1);
       
    } else {
        return data = 'Geen antwoord'
    } 
      
});
```

Vandaag was weer goede dag. Ik merk dat ik iedere dag meer leer. Ik heb het idee dat ik nu begrijp hoe ik ```.map``` kan gebruiken. Nu genieten van mijn weekend...