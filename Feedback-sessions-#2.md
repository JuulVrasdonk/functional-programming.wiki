## Donderdag 4 November ⛅️☁️❄️

Vandaag ben ik weer naar school om daar verder te werken aan mijn code en de documentatie te fixen. Ik wilde ervoor zorgen dat ik alleen de steden van bestemming in een array kon zetten. Ik besloot niet verder te gaan met de geocoder API en te focussen op het wegfilteren van de ```city: null```. Ik had al een stukje code uit week 1 waarmee ik de oude vraag verving voor een kortere versie: 
```
if(new_key) {
            // Definieer een nieuwe property (key met value) voor singleData, met als key "new_key"
            Object.defineProperty(singleData, new_key,
                // Kopieer de VALUE (singleQuestion) van de OORSPRONKELIJKE KEY (singleQuestion) en voeg die toe aan het object (singleData)
                Object.getOwnPropertyDescriptor(singleData, singleQuestion));
                // Verwijder de oude "key" nu we de nieuwe al hebben gedefinieerd
            delete singleData[singleQuestion];
            
        }
```
Ik hoopte dat ik deze code kon gebruiken om de ```city: null``` te deleten. Ik probeerde dat op deze manier: 
```
 citiesArray.push(city)  
    if(typeof city == !'string') {
      delete city
    }
```
Dit werkte niet...
Ik vroeg Daan of hij even mij kon kijken. Daan zei dat ik het andersom moest proberen. Ik moest de bestaande cities pushen naar een array en deze loggen. Dit werkte! 

Hierna ben ik verder gegaan met het fixen van mijn readme. 
