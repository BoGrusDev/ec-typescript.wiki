# Basic
JavaScript är ganska bra som det är och du kanske undrar. Behöver jag verkligen lära mig TypeScript? Tekniskt behöver du inte lära sig TypeScript för att vara en bra utvecklare, de flesta gör det bra utan det. Men att arbeta med TypeScript har definitivt fördelarna:


* På grund av den statiska typningen är kod som skrivs i TypeScript mer förutsägbar och är i allmänhet lättare att felsöka.
* Gör det enklare att organisera kodbasen för mycket stora och komplicerade appar tack vare moduler, namn områden och starkt OOP-stöd.
* TypeScript har ett kompileringssteg till JavaScript som fångar alla typer av fel innan de når runtime och bryter något.
* Det kommande Angular 2-ramverket är skrivet i TypeScript och det rekommenderas att utvecklare använder språket i sina projekt också.
* Angular 2 är en av de hetaste ramarna just nu och använder sig av TypeScript.

# Statisk typning

En mycket särskiljande egenskap hos TypeScript är stöd för statisk typing. Det betyder att du kan deklarera typerna av variabler, och kompilatorn kommer att se till att de inte tilldelas felaktiga typer av värden. Om typdeklarationer utelämnas kommer de automatiskt att härledas från din kod.

Här är ett exempel. Eventuella variabler, funktionsargument eller returvärde kan ha sin typ definierad vid initialisering:

```
var burger: string = 'hamburger',     // String 
    calories: number = 300,           // Numeric
    tasty: boolean = true;            // Boolean

// Alternatively, you can omit the type declaration:
// var burger = 'hamburger';

// The function expects a string and an integer.
// It doesn't return anything so the type of the function itself is void.

function speak(food: string, energy: number): void {
  console.log("Our " + food + " has " + energy + " calories.");
}

speak(burger, calories);
```

Eftersom TypeScript kompileras till JavaScript, och den senare inte har några aning om vilka typer som är, tas de helt bort:

Men om vi försöker göra något olagligt, kommer vi att varna oss om att det finns ett fel i vår kod vid sammanställning. Till exempel:

Här är några av de vanligaste datatyperna:

-	Nummer - Alla numeriska värden representeras av taltypen, det finns inte separata definitioner för heltal, floats eller andra.
-	String - Texttypen, precis som i vanilj JS-strängar, kan omges av "singel citat" eller "dubbel citat".
-	Boolean - sant eller felaktigt, med 0 och 1 kommer att orsaka ett kompileringsfel.
-	Any - En variabel med den här typen kan ha dess värde inställt på en sträng, ett tal eller något annat.
-       Har två möjliga syntaxer: my_arr: number []; eller my_arr: Array <number>.
-	Void - Används på funktion som inte returnerar någonting.


## Exempel
### string
* let firstName:string = "Kalle";
* let lastName:string = "Karlsson";

### number
* let age: number = 40:
* let price: number = 525.50;
* let goals = 123;

### boolean
* let allIsOK: boolean = false;
* let allIsOk: boolean = true;

#### array
* let goal: goal[] = [4, 7, 12];
* let namn: Array<string>;
* let products: Array<myObject>

### any
* let notSure: any = 4;
* notSure = "maybe a string instead";
* notSure = false; // okay, definitely a boolean

### enum

### void

### tuple

### null and undefined

### never

# type assertions

# Interfaces

# Function

# Classes