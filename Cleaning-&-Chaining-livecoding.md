## Donderdag 🌤☀️

Gister was ik flink aan het struggle met het selecteren van mijn values. Ook wiste ik niet goed wat ```.map``` was. Gister avond besloot ik een uitleg filmpje op je Youtube te kijken. In dit filmpje werden ```.forEach``` en ```.map``` met elkaar vergeleken. Er werd verteld dat ```.forEach``` over de array zelf heen loopt terwijl ```.map``` een nieuwe array maakt. Door dit filmpje begreep ik de werking van ```.map``` wel, ik wist alleen nog niet waar ik dit moest gebruiken in mijn code. 
***
### Live coding session: Cleaning & Chaining

Tijdens de live coding session gingen we vooral simpele functies schrijven die allemaal een eigen taak hadden, zo haalde een functie alle vraagtekens weg. Deze functies konden voor verschillende values worden gebruikt. Daarna werden de verschillende functies (met allemaal hun eigen taak) aangeroepen om zo een chain te vormen. Het concept chaining was goed te begrijpen, ik vond het jammer dat loops niet echt werden besproken in de sessie. 
*** 

Na de live coding session ging ik verder met het opschonen van mijn values. Ik wilde weten hoeveel mensen front-end developer wilde worden. Ik had zelf deze code geschreven. Dit werkte ook maar het was wel nogal omslachtig. 
```
const frontEndArr = []

const hoeveelAntwoord = cleanedLaterGroot.map((data) => {    

    
 switch(data) {
     case "Front-end developer":
     frontEndArr.push('Front-end developer')
     break;
 }
})

console.log(frontEndArr.length);
```
Samen met Daan kwamen we tot een elegantere oplossing. Namelijk deze: 
```
const counts = {};

for (const num of cleanedLaterGroot) {
  counts[num] = counts[num] ? counts[num] + 1 : 1;
}

const occurrences = cleanedLaterGroot.reduce((acc, curr) => {
    return acc[curr] ? ++acc[curr] : acc[curr] = 1, acc
  }, {});

const occurencesSortValues = Object.values(occurrences).sort((a,b) => b[1]-a[1])

console.log(occurencesSortValues);
```
_Bron: https://stackoverflow.com/questions/5667888/counting-the-occurrences-frequency-of-array-elements_

Met deze code kan ik de antwoorden uit de laterGroot vraag optellen en sorteren.
Uiteindelijk was het dus een succesvolle dag, waarin ik veel heb geleerd. Morgen wil ik mijn values allemaal op dezelfde manier gaan stijlen.
# 


