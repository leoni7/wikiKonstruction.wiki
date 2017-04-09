# Aufbau der Seite
Die Seite ist als eine Single Page Application (SPA) implementiert, was bedeutet, dass die Seite nicht aus statischen HTML Seiten aufgebaut ist, sondern dynamisch generiert wird.
Technisch gesehen befindet sich ein Nutzer während der Navigation durch die Anwendung stets auf der selben Seite, hat aber den Eindruck selbe stetig zu wechseln. Die Nachfolgenden "Seiten" werden als Screens bezeichnet und sind als die Oberfläche zu verstehen, die der Benutzer zu sehen bekommt und mit welcher er interagiert.
Technisch basiert die SPA immer noch auf einer HTML Seite, der index.html, die bei einem Seitenaufruf normal geladen wird. Mit ihr sind alle Scripts und auch das Style-Sheet eingebunden, welche direkt im Anschluss nachgeladen werden.
Als zentraler Logik-Baustein fungiert die utils.js Datei, welche bei ihrer Initialisierung die Applikation lauffähig macht. Dafür überprüft sie zunächst das Vorhandensein der relevanten Daten im Local Storage, bzw. deren Aktualität. Sollten sie nicht vorhanden oder veraltet sein, werden sie asynchron nachgeladen.
Wie bereits erwähnt hat eine SPA keine echte Seitenstruktur mit verschiedenen HTML-Dateien, wie es bei einer klassischen Website der Fall ist. Dennoch soll dem Benutzer der Eindruck vermittelt werden er navigiere auf einer eben solchen Anwendung. Aus diesem Grund verändert sich beim Wechslen des Screens auch die Adressleiste des Browsers, sodass der Eindruck entsteht man habe soeben eine neue Seite aufgerufen. In Wahrheit aber werden die neuen Inhalte durch JavaScript dynamisch erzeugt. Hierfür werden eventuell verwendete Ressourcen wie Bilder über AJAX-Calls nachgeladen.
Eine genauere Erläuterung der Funktionsweise von utils.js findet sich im entsprechenden Abschnitt.

## utils.js
Alle relevanten Funktionalitäten der Applikatin EPOS sind in utils.js zusammengefasst.
Darunter fallen die folgenden Punkte:
* Seiteninitialisierung
* Routing
* Inhaltsgenerierung
* HTTP Requests
* Warenkorbverwaltung

| Aufgabenbereich | JavaScript Funktion | Beschreibung |
|-----------------|---------------------|--------------|
| Seiteninitialisierung | initMain()    | Es werden in dieser Methode alle relevanten Busines Daten abgefragt und ggf. geladen bzw. aktualisiert. |
| Routing         | setNewUrl()         | Die neu angeforderte URL wird in die HTML5 History eingefügt, wodurch sie dem Browser bekannt gemacht wird. |
| Routing         | forward()           | Die angeforderte URL wird an set NewUrl übergeben und die mit diesem Request asoziierte Seite wird über die entsprechende Methode aufgebaut. |
| Inhaltsgenerierung | goToIndex()      | Es wird der Index Screen aufgebaut, also die Startseite aufgerufen. |
| Inhaltsgenerierung | goToArticles()   | Die Artikelübersicht wird aufgebaut. |
| Inhaltsgenerierung | goToArticleView() | Eine detaillierte Ansicht eines bestimmten Artikels wird aufgebaut. |
| Inhaltsgenerierung | goToCheckout()   | Der Checkout Screen wird aufgebaut, von dem aus man die Bestellung abschließen kann. |
| Inhaltsgenerierung | buildCartFromLocalStorage() | Aus dem im Local Storage gespeicherten Warenkorb wird eine menschlich verständliche Darstellung generiert. |
| Inhaltsgenerierung | priceToString()  | Der mitgegebene Preis wird aus einer Zahl zu einem menschlich leicht lesbaren String geparst. |
| Inhaltsgenerierung | getExtraIngredientsAsString() | Eine übergebene Liste von Zutats-Objekten wird zu einem menschlich lesbaren String geparst. |
| Inhaltsgenerierung | showToasterNotification() | Eine für den Nutzer bestimmte Nachricht wird über eine einschwebende Blase (Toaster) am unteren Bildschirmrand angezeigt. |
| HTTP Requests   | performXhr()        | Diese Funktion agiert als generische Request Schnittstelle zum Server, mit ihr lassen sich alle HTTP Request Methoden ausführen. doGet() und doPost() fungieren hierbei als Wrapper für den jeweiligen Request Typen. |
| HTTP Requests   | doGet()             | Es wird ein HTTP GET Request ausgeführt. Dabei muss die Request URL übergeben werden. Außerdem kann in einer Callback-Action festgelegt werden was geschehen soll, sobald der Request abgeschlossen ist. |
| HTTP Requests   | doPost()            | Es wird ein HTTP POST Request ausgeführt. Dabei muss die korrekte Payload mitsamt der Request URL übergeben werden. Außerdem kann in einer Callback-Action festgelegt werden was geschehen soll, sobald der Request abgeschlossen ist. |
| Warenkorbverwaltung | addToCart()     | Der angegebene Artikel wird in den Warenkorb eingefügt. Sollte er bereits vorhanden sein, wird lediglich seine Anzahl um 1 inkrementiert. |
| Warenkorbverwaltung | removeFromCart() | Der Artikel an der angegebenen Stelle wird aus dem Warenkorb entfernt. Sollte er mehrfach vorhanden sein, wird lediglich seine Anzahl um 1 reduziert. |
| Warenkorbverwaltung | doCheckout()    | Es werden alle für relevanten Daten für den Checkout zusammengefasst und in einem Post Request abgeschickt. |

## notVue.js
Nach dem bestehenden Pflichtenheft war geplant vue.js zur Implementierung eines dynamischen DOMs zu verwenden. Da es gilt bei der Implementierung der Website keine Frameworks zu verwenden, wurde die Entscheidung getroffen, die Kern-Funktionalität von vue.js in einer eigenen Bibliothek zur Verfügung zu stellen - **notVue.js**. 

Ziel dabei war es die Entwicklung von UI und JS Logik zu trennen, damit die Parteien nicht den Code der anderen kennen müssen um dynamische Inhalte darzustellen.

### notVue Objekt
Alle dynamischen Elemente und Daten der Website werden somit in einem zentralen notVue Objekt gespeichert

Ein Objekt mit Beispieldaten könnte wie folgt aussehen:

```JavaScript
var notVue = new notVue({
    el: '#el',
    data: {
        cost: 50,
        input: 'Fill me'
    }
});
```

### Variablen ersetzen
So kann z.B. eine Variable "cost" im JavaScript erstellt und befüllt werden. Wenn im HTML Code ein Text mit der Formatierung {{cost}} vorkommt, kann dieser mit einem Aufruf von replaceVarsInDOM() durch den Inhalt der Variable ersetzt werden.

```HTML
<h1>Dynamischer Inhalt: {{cost}}</h1>
```

wird somit während der Laufzeit zu

```HTML
<h1>Dynamischer Inhalt: 50.0</h1>
```

Dies soll das Erstellen von dynamischem Inhalt vereinfachen, ohne tiefere JavaScript Kenntnisse zu erfordern.
Zudem wird die Wartbarkeit des HTML Codes erhöht, da alle dynamischen Elemente schon in diesem erkennbar sind.
Logik findet sich ausschließlich in den JavaScript Dateien wieder.

### Dynamische Input Felder
Damit die input Felder der Anwendung automatisch die JS Variablen verändern können, ohne dafür eigene (ggf. fehleranfällige) Logik zu implementieren, besitzt notVue.js die Möglichkeit diesen "nv-model" Attribute zu geben.

Um beispielsweise in eine Variable "cost" im JavaScript zu schreiben, kann man ein input Feld wie folgt anlegen:

```HTML
<input nv-model="cost"></input>
```
## Serverseitige Ordnerstruktur

```
.
+-- Client
|   +-- ingredientimg
|   |   +-- anchovies.png
|   |   +-- artichokes.png
|   |   +-- ...
|   |   +-- tuna.png
|   +-- js
|   |   +-- LocalDatastore.js
|   |   +-- notVue.js
|   |   +-- notVueInstructions.js
|   |   +-- utils.js
|   +-- pizzaimg
|   |   +-- capricciosa.png
|   |   +-- frutti-di-mare.png
|   |   +-- ...
|   |   +-- toskana.png
|   +-- art_background.jpg
|   +-- design.css
|   +-- goback.png
|   +-- index.html
|   +-- ahopping-cart.png
+-- Server
|   |   +-- application_server
|   |   |   +-- app.py
|   |   |   +-- bspJobsystem.py
|   |   |   +-- cookies.py
|   |   |   +-- datastore.py
|   |   |   +-- utils.py
|   |   |   +-- validation.py
|   |   +-- datastore
|   |   |   +-- mimes.json
|   |   |   +-- primary.json
|   |   |   +-- secondary.json
|   +-- footer.html
|   +-- header.html
+-- init_bash.sh
+-- init_cmd.bat
```