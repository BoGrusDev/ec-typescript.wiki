## Utveckla en Valuta räknare för en demo till kund
*Detta är de förutsättningar vi har, att plocka ihop det är eran uppgift.*

### Skapa en JSON fil med med innehållande valuta kurser
* GBP, Brittiska pund , 11.55
* USD, Amerikanska dollar, 8.98
* SEK, Svenska kronor, 1.00
* CHF, Schweiziska franc, 9.08
* CNY, Kinesiska ytan, 1.33

### GUI och funktionalitet
* Skriv ett enkelt gränstitt där valuta kod från och till anges samt belopp.
* Beräkna vad svaret:
* Exempel:
  * Från: SEK 
  * Till: USD
  * Belopp: 100 (SEK)
  * Ger svaret: 11,13 (USD)
* Ny beräkning ska kunna ske direkt

### App ska skrivas i TypeScript
* Valutor hämtas via fetch
* Lagras i en class




  



 







Skriv en funktion som gör en Fetch och returnerar en Promise 
-	Typ: GET
-	URL: https:/inga-pengarserver.se/api
-	Parameter: valuta och kurs och ska komma via funktionsanropet
-	Om allt gå rätt:
o	Skapa ett JavaScript-objekt av resultatet
o	Tilldela JavaScript-objektet till den variabel moreMoney i ”global scope”.
o	Definiera även variabeln moreMoney. 
-	Om allt går fel returnera fel meddelande i Promisen
