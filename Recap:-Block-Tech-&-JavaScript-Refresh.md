## Dinsdag 26 Oktober 💨☁️

Vandaag was een belangrijke dag voor mij aangezien ik Blok Tech niet had gevolgd. Tijdens de recap kwam ik erachter dat ik best wel veel stof al eens had gebruikt. Maar het was wel allemaal ver weg gezakt. Ik merkte wel dat nog wat praktische zaken over mijn workflow als developer nieuw waren. 

Na de recap ging ik beginnen aan het opschonen van de dataset. 
Het lukt me alleen niet om fetch op deze manier te gebruiken:
```
fetch('tech-track-dataset.json').then(response => {

return response.json();


}).then(data => {

    console.log(data);
    // console.log(data);

}).catch(err => {});
```

Daarom besloot ik om require te gebruiken op deze manier:
```
const data = require('./tech-track-dataset.json');
```

Dit werkte voor mij wel, dus besloot ik voor nu om _require_ te gebruiken. 
Daarna ging ik kijken of ik de vragen om kon zetten naar korte kernwoorden. 

```
 alleData.forEach(singleData => {
 Object.keys(singleData).forEach(singleQuestion => {
   console.log(singleQuestion);
 });
 });
```

Dit werkte niet helemaal zoals gehoopt...
Maar samen met Robert kwam ik op de volgende oplossing:
```
// Loop over alle data en pak ieder individueel object.
data.map(singleData => {
    // Definieer de nieuwe key, maar geef er nog geen variable aan
    let new_key;
    
    // Voor iedere key in het object, loop als een array
    Object.keys(singleData).map(singleQuestion => {

        // singleQuestion is een array met alle object "keys"

        // Afhankelijk van de key (singleQuestion, doe iets per verschillende vraag)
        switch(singleQuestion) {
            case "Wat is je oogkleur?":
                new_key = "oogkleur";
                break;
            case "Wat is je favoriete soort huisdier?":
                new_key = "huisdier";
                break;
            case "Wat is je favoriete windrichting?":
                new_key = "windrichting";
                break;
            case "Op een schaal van 1 tot 10, hoeveel zin heb je in de Tech Track?":
                new_key = "zinInTechTrack";
                break;
            case "Kies zelf of je deze vraag beantwoord.":
                new_key = "kiesAntwoord";
                break;
            case "Wat is je favoriete datum?":
                new_key = "datum"
                break;
            case "Wat is je favoriete datum, maar nu in tekst!":
                new_key = "datumTekst";
                break;
            case "Wat is je favoriete zuivelproduct?":
                new_key = "zuivelproduct";
                break;
            case "Welke kleur kledingstukken heb je aan vandaag? (Meerdere antwoorden mogelijk natuurlijk...)":
                new_key = "kleurKledingstukken";
                break;
            case "Op welke verdieping van het TTH studeer je het liefst?":
                new_key = "verdieping";
                break;
            case "Wat wil je worden als je groot bent?":
                new_key = "laterGroot";
                break;
            case "Wat wilde je later worden als je groot bent, maar nu toen je zelf 8 jaar was.":
                new_key = "laterGroot8";
                break;
            case "Kaas is ook een zoogdier?":
                new_key = "kaasZoogdier";
                break;
            case "Als je later een auto zou kopen, van welk merk zou deze dan zijn?":
                new_key = "automerk";
                break;
            default:
                // Als ie niet bestaat, maak 'm dan undefined
                new_key = undefined;
                break;
        }

        // Als de vraag zelf een nieuwe key heeft, voer dan de volgende code uit.
        if(new_key) {
            // Definieer een nieuwe property (key met value) voor singleData, met als key "new_key"
            Object.defineProperty(singleData, new_key,
                // Kopieer de VALUE (singleQuestion) van de OORSPRONKELIJKE KEY (singleQuestion) en voeg die toe aan het object (singleData)
                Object.getOwnPropertyDescriptor(singleData, singleQuestion));
                // Verwijder de oude "key" nu we de nieuwe al hebben gedefinieerd
            delete singleData[singleQuestion];
            
        }
        
        
        
    });
    
});
```

Dit werkte goed en ik sloot hier de dag mee af.
