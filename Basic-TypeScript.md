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

Men om vi försöker göra något otillåtet, kommer vi att varna oss om att det finns ett fel i vår kod vid sammanställning. Till exempel:

Här är några av de vanligaste datatyperna:

-	**Nummer** - Alla numeriska värden representeras av taltypen, det finns inte separata definitioner för heltal, floats eller andra.
-	*String** - Texttypen, precis som i vanilj JS-strängar, kan omges av "singel citat" eller "dubbel citat".
-	**Boolean** - sant eller felaktigt, med 0 och 1 kommer att orsaka ett kompileringsfel.
-	**Any** - En variabel med den här typen kan ha dess värde inställt på en sträng, ett tal eller något annat.
-       Arrays - Har två möjliga syntaxer: my_arr: number []; eller my_arr: Array <number>.
-	**Void** - Används på funktion som inte returnerar någonting.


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

### array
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

# Interface

Interface (gränssnitt) används för att typkontrollera om ett objekt passar en viss struktur. Genom att definiera ett gränssnitt kan vi namnge en viss kombination av variabler, se till att de alltid kommer att gå ihop. När de översätts till JavaScript försvinner gränssnittet - deras enda syfte är att hjälpa till i utvecklingsfasen.

I det följande exemplet definierar vi ett enkelt gränssnitt för att typkontrollera en funktions argument:
```
// Here we define our Food interface, its properties, and their types.
interface Food {
    name: string;
    calories: number;
}

// We tell our function to expect an object that fulfills the Food interface. 
// This way we know that the properties we need will always be available.
function speak(food: Food): void{
  console.log("Our " + food.name + " has " + food.calories + " calories.");
}

// We define an object that has all of the properties the Food interface expects.
// Notice that types will be inferred automatically.
var ice_cream = {
  name: "ice cream", 
  calories: 200
}

speak(ice_cream);
```

Ordingen spelar ingen roll. Vi behöver bara de nödvändiga egenskaperna för att vara närvarande och vara den rätta typen. Om något saknas, har fel typ, eller heter annorlunda, kommer kompilatören att varna oss.

```
interface Food {
    name: string;
    calories: number;
}

function speak(food: Food): void{
  console.log("Our " + food.name + " has " + food.calories + " grams.");
}

// We've made a deliberate mistake and name is misspelled as nmae.
var ice_cream = {
  nmae: "ice cream", 
  calories: 200
}

speak(ice_cream);
main.ts(16,7): error TS2345: Argument of type '{ nmae: string; calories: number; } 
is not assignable to parameter of type 'Food'. 
Property 'name' is missing in type '{ nmae: string; calories: number; }'.
```

# Classes

När du bygger storskaliga appar, föredras objektorienterad programmeringstyp av många utvecklare, framför allt på språk som Java eller C #. TypeScript erbjuder ett klasssystem som mycket liknar det på dessa språk, inklusive arv, abstrakta klasser, gränssnitt implementeringar, setters / getters och mycket mer.

Klasserna är sedan ECMAScript 2015 inbyggda i vanilj JS och kan användas utan typScript. De två implementeringarna är mycket lika men har sina skillnader, typScript är lite strängare.

Fortsatt med mattemat, här är en enkel TypeScript-klass:
```
class Menu {
  // Our properties:
  // By default they are public, but can also be private or protected.
  items: Array<string>;  // The items in the menu, an array of strings.
  pages: number;         // How many pages will the menu be, a number.

  // A straightforward constructor. 
  constructor(item_list: Array<string>, total_pages: number) {
    // The this keyword is mandatory.
    this.items = item_list;    
    this.pages = total_pages;
  }

  // Methods
  list(): void {
    console.log("Our menu for today:");
    for(var i=0; i<this.items.length; i++) {
      console.log(this.items[i]);
    }
  }

} 

// Create a new instance of the Menu class.
var sundayMenu = new Menu(["pancakes","waffles","orange juice"], 1);

// Call the list method.
sundayMenu.list();
```

Den som har skrivit minst en bit av Java eller C # borde hitta denna syntax bekvämt bekant. Detsamma gäller för arv:
```
class HappyMeal extends Menu {
  // Properties are inherited

  // A new constructor has to be defined.
  constructor(item_list: Array<string>, total_pages: number) {
    // In this case we want the exact same constructor as the parent class (Menu), 
    // To automatically copy it we can call super() - a reference to the parent's constructor.
    super(item_list, total_pages);
  }

  // Just like the properties, methods are inherited from the parent.
  // However, we want to override the list() function so we redefine it.
  list(): void{
    console.log("Our special menu for children:");
    for(var i=0; i<this.items.length; i++) {
      console.log(this.items[i]);
    }

  }
}

// Create a new instance of the HappyMeal class.
var menu_for_children = new HappyMeal(["candy","drink","toy"], 1);

// This time the log message will begin with the special introduction.
menu_for_children.list();
```
# Generics

Generics är mallar som tillåter samma funktion att acceptera argument av olika olika typer. Att skapa återanvändbara komponenter med hjälp av generics är bättre än att använda vilken datatyp som helst, eftersom generics bevarar de typer av variabler som går in och ut ur dem.

Ett snabbt exempel skulle vara ett manus som tar emot ett argument och returnerar en array som innehåller samma argument.
```
/ The <T> after the function name symbolizes that it's a generic function.
// When we call the function, every instance of T will be replaced with the actual provided type.

// Receives one argument of type T,
// Returns an array of type T.

function genericFunc<T>(argument: T): T[] {    
  var arrayOfT: T[] = [];    // Create empty array of type T.
  arrayOfT.push(argument);   // Push, now arrayOfT = [argument].
  return arrayOfT;
}

var arrayFromString = genericFunc<string>("beep");
console.log(arrayFromString[0]);         // "beep"
console.log(typeof arrayFromString[0])   // String

var arrayFromNumber = genericFunc(42);
console.log(arrayFromNumber[0]);         // 42
console.log(typeof arrayFromNumber[0])   // number
```

Första gången vi anropade funktionen ställer vi manuellt in typen till sträng. Detta är inte nödvändigt eftersom kompilatorn kan se vilket argument som har passerat och automatiskt bestämmer vilken typ som passar bäst, som i det andra samtalet. Även om det inte är obligatoriskt, anses typ av typ varje gång anses vara god praxis eftersom kompilatorn kanske inte kan gissa rätt typ i mer komplexa scenarier.


# Promisses
Promisses är en mycket väsentlig del i TypeScript i de senaste versioner, och är en av grundstenarna att förenkla och skriva ”bättre” kod. 

Ett Promise (löfte) är ett objekt som representerar eventuell slutförande eller misslyckande av en asynkron operation. Eftersom de flesta är användare av redan skapade promisses löften, kommer först här beskrivas hur man använder redan skapade Promisses. 

I huvudsak är en Promisses ett återkommande objekt som du kopplar en callback, i stället för att kopplade den till en funktion.


# Fetch

Även om fetch inte direkt är en TypeScript del utan en JavaScript del är den mycket förkommande i rena TypeScript applikationer.

Fetch API ger ett gränssnitt för att hämta resurser (inklusive över nätverket). På samma sätt som XMLHttpRequest, men Ftech APIet ger en mer kraftfull och flexibel funktionalitet.

Fetch ger en generell definition av förfrågnings- och svars objekt (och andra saker som är inblandade i nätverksförfrågningar). Detta gör det möjligt för dem att användas överallt där de behövs i framtiden, oavsett om det gäller servicearbetare, Cache API och andra liknande saker som hanterar eller ändrar förfrågningar och svar eller någon form av användningsfall som kan kräva att du skapar egna svar programmässigt.

Det ger också en definition för relaterade begrepp som CORS och HTTP origin header semantics, ersätter deras separata definitioner på andra ställen.

För att göra en förfrågan och hämta en resurs, fetch () -metoden. Den implementeras i flera gränssnitt, särskilt Window and WorkerGlobalScope. Detta gör det tillgängligt i stort sett alla sammanhang som du kanske vill hämta resurser i.

Metoden Fetch () tar ett obligatoriskt argument, vägen till resursen du vill hämta. Det returnerar ett löfte som löser svaret på den förfrågan, oavsett om det är framgångsrikt eller inte. Du kan också valfritt passera i ett init-alternativobjekt som det andra argumentet 

När ett svar har hämtats finns det ett antal metoder tillgängliga för att definiera vad kroppsinnehållet är och hur det ska hanteras 


## GET exempel
````
let myList: any;

fetch("service/service.php?action=GetList")
    .then(function(response) {
        return response.json();
    })
    .then(function(data) {
        myList = data;
    })  
    .catch(function (error) {
        console.log(error);
    });
});
```

## POST exempel
```
var param:any  =  {};
    param._action = "Update";
    param._todo_id = toDo.toDoId;
    // Text att updatera
    param.todo = "Ring och beställ plank";
    param.status = "p";
    
    fetch("service/", { 
        method: "POST",
        mode: "cors",
        cache: "no-cache",
        credentials: "same-origin",
        headers: {
            "Content-Type": "application/json; charset=utf-8"
        },
        redirect: "follow",
        referrer: "no-referrer",
        body: JSON.stringify(param)
    }) 
    .then(function (response) {
        return response.json();
        console.log('OK');
    })     
    .catch(function (error) {
        console.log(error.message);
    });
}
````

# TypeScript and Browser

# Modules

Ett annat viktigt koncept när man arbetar med stora appar är modularitet. Att ha din kod uppdelad i många små återanvändbara komponenter hjälper ditt projekt att hålla sig organiserat och förståeligt, jämfört med att ha en enda 10000-linjersfil för allt.

TypeScript introducerar en syntax för export och import av moduler, men kan inte hantera den faktiska anslutningen mellan filer. För att aktivera externa moduler TS är beroende av tredjepartsbibliotek: require.js för webbläsarprogram och CommonJS för Node.js. Låt oss ta en titt på ett enkelt exempel på TypeScript-moduler med require.js:

Vi kommer att ha två filer. En exporterar en funktion, den andra importen och kallar den.

*** exporter.ts***
```
var sayHi = function(): void {
    console.log("Hello!");
}

export = sayHi;
```
*** importer.ts ****
```
import sayHi = require('./exporter');
sayHi();
```

Nu måste vi ladda ner require.js och inkludera det i en skript tagg - se hur här. Det sista steget är att sammanställa våra två .ts-filer. En extra parameter måste läggas till för att berätta för TypeScript att vi bygger moduler för require.js (även kallad AMD), i motsats till CommonJS.

## Third-party Declaration Files

När du använder ett bibliotek som ursprungligen utformades för regelbunden JavaScript, måste vi ange en deklarationsfil för att göra det biblioteket kompatibelt med TypeScript. En deklarationsfil har förlängningen .d.ts och innehåller olika uppgifter om biblioteket och dess API.


TypScript-deklarationsfiler skrivs vanligtvis för hand, men det finns en stor chans att biblioteket du behöver redan har en .d.ts. fil skapad av någon annan. DefinitelyTyped är det största offentliga repository, innehållande filer för över tusen bibliotek. Det finns också en populär Node.js-modul för hantering av TypeScript-definitioner som heter Typings.

Om du fortfarande behöver skriva en förklaringsfil själv kommer den här guiden att komma igång.