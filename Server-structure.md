Der Server besteht aus den folgenden Hauptkomponenten: 
* **Multithreaded HTTP Endpoint**
* **HTTP Request Handler**
* **Business Data Operator**
* **Datastore**
* **Cookiemanager**
* **RequestValidator**
	
## HTTP Endpoint

Der **`HTTP Endpoint`** ist eine Erweiterung des `http.server (legacy: BaseHttpServer)` Frameworks.
Bei der Erweiterung handelt es sich um eine Multithreading Funktionalität.
Dabei wird bei einer blockierenden Anfrage eines Clients der restliche Betrieb nicht blockiert.
Dem HTTP Endpoint wird ein `Custom Request Handler` übergeben, an welchen die Anfragen delegiert werden.

## HTTP Request Handler

Bei dem **`HTTP Request Handler`** handelt es sich um eine Erweiterung des `http.server.BaseHTTPRequestHandler`.
Der Request Handler ist der zentrale Verarbeitungspunkt der Server-Anwendung.
Die primäre Unterscheidung der zu verarbeitenden Anfrage erfolgt anhand der `HTTP Request Method`.
Für jede HTTP Request Method wird eine Fallunterscheidung vorgenommen, um dann die respektive Methode im Request Handler aufzurufen.

### Informationen der Anfrage
Dabei erfolgt eine Extraktion der zur Identifikation der Business-Operation notwendigen Informationen.
Bei den Informationen der Anfrage handelt es sich um:
* den HTTP-Header **Content-Type**, welcher *statische Ressourcen-Anfragen* und *API-Anfragen* unterscheidet
* den HTTP-Header **Path**, welcher den Pfad der statischen Ressource oder die angefragte API Funktion darstellt
* den HTTP-Header **If-None-Match**, sofern präsent, beinhaltet einen eindeutigen Wert einer vom Client geschachteten Ressource
* den HTTP-Header **Cookie**, sofern präsent, beinhaltet einen dem Client zugeordneten Cookie, um eine User-Session zu assoziieren
* den HTTP-Body mit der Datenfracht

### Fallunterscheidung
Die Strategie ist die Fallunterscheidung anhand verschiedener Priorisierungen der Informationen durchzuführen.
* Der **Content-Type** stellt die initiale Fallunterscheidung, ob *API-Call* oder *statische Ressourcen-Anfrage*, dar.
* Der **Path** entscheidet über den Aufruf des *respektiven API-Calls* oder der *statisches Resource*.

### If-None-Match-Wert
Der **`If-None-Match Wert`** stellt einen dem Client bekannten **ETag** Wert dar, welcher bei der initialen Anfrage des Datensatzes vom Server geliefert wird.
Dadurch kann bei unterschiedlicher Version  der Ressource ein Update vom Client erkannt bzw. vom Server signalisiert werden.
Sollte der Client eine ältere Revision (`ETag`) in der Anfrage übermitteln, sendet der Server die neue Version inklusive der neuen Revisionsnummer. 

### Cookie
Der **`Cookie`** wird zur Identifizierung der Sitzung verwendet und wird in jedem Fall, API-Call und statische Ressourcen-Anfragen, geprüft und verarbeitet.

Weitere Informationen hier [Cookies und Session Management](https://github.com/Pzzio/EPOS/wiki/Cookie-und-Session-Management) 
### HTTP-Body
Der **`HTTP-Body`** wird ausschließlich bei dem Auschecken des Warenkorbs verarbeitet.
Dort befindet sich ein vom Client übermittelter JSON Datensatz mit einer Anfrage zur Bestellungsinitiierung.
Dieser Datensatz beinhaltet alle nötigen Informationen für eine vollständige Bestellung.

Bei der Versorgung des Clients mit statisch angefragten Resourcen, werden diese anhand des Pfades vom Dateisystem geladen.
Bei der Versorgung des Clients mit dynamischen Daten von den API-Calls, wird anhand des Pfades der API-Call identifiziert und aufgerufen.

## Request Handler
Der **`Request Handler`** greift über den Business Data Operator auf die nötigen API-Call Daten.
Es wird ein implizites Caching-System verwendet, um Daten der API-Calls als auch die Daten statischen Ressourcen dem Client offline zur Verfügung zu stellen.
Ziel dieser Strategie ist es die Serverlast i.V.m. dem Session-system **minimal** zu halten.

API-Calls werden stets mit einem benutzerdefinierten *Content-Type* empfangen und übermittelt.
Bei jeder Anfrage auf statische Ressourcen wird vorerst überprüft, ob diese sich auf dem Dateisystem befinden.
Sollte die statische Ressource oder der API-Call nicht gefunden werden, so wird dem Client eine `NOT_FOUND-Rückmeldung` geliefert.

## Busines Data Operator

Bei dem **`Business Data Operator`** handelt es sich um ein **High-Level Object** zur Bereitstellung der allgemeinen Businessdaten der speziellen API-Calls.
Dabei werden einige gekapselte Methoden zur Verfügung gestellt, welche als primäre Schnittstelle auf den Zugriff der Persistenz dient.
Vorgesehen ist es, dass der Business Data Operator eine zentrale Stelle zur *Validierung* und *benutzerdefinierten Verarbeitung der Daten der Persistenz* darstellt.
Der Business Data Operator greift dabei unmittelbar auf das Persistenz-Objekt (Datastore) zu.

## Datastore

Der **`Datastore`** stellt die tatsächliche Implementierung der Persistenz dar. Dabei wird intern ein endgültiger Speicher aggregiert und gebunden.
Es werden ausschließlich JSON Datensätze i.V.m. einer Datei auf dem Filesystem behandelt.

Das **_Utility Object `JsonDto`_** (JavaScript Object Notation Data Transfer Object) stellt eine substanzielle Brücke zur Bearbeitung und Behandlung von JSON Datensätzen dar.
Das `JsonDto` wird vom Datastore für alle klassifizierten Datenobjekte verwendet.

Der Datastore bezieht sich auf zwei Dateien im Dateisystem.
Die *primäre Datei* ist für idempotente API-Operationen vorgesehen. Hier finden exklusive Leseoperationen statt.
Die *sekundäre Datei* ist ausschließlich für nicht-idempotente API-Operationen vorgesehen. Hier findet exklusiv das Einfügen neuer Bestellungsdatensätze statt.

Bei der Initialisierung wird der der Inhalt der beiden Dateien in den Heap geladen.
Damit sind Änderungen am *primären Datensatz* währen der Serverlaufzeit für die Anwendung unwirksam.

Der *sekundäre Datensatz* wird mit jedem validen Bestellungseingang mit dem Datensatz des Bestellungseingangs ergänzt.
Da der HTTP Endpunkt eine Multithreading Funktionalität aufweist, muss das Schreiben auf das Dateisystem hier synchronisiert werden.
Dazu wird in trivialer Mechanismus für ein *FIFO Scheduling* der Schreiboperationen eingesetzt.

## Cookiemanager

Bei dem **`Cookiemanager`** handelt es sich um eine Hilfseinheit zur Realisierung des Session-Managements.
Dabei passiert jede HTTP Anfrage den Cookiemanager um die Lastbegrenzung durchführen zu können.

Der Cookiemanager entscheidet über das Erstellen, Assoziieren und Abbauen der Kundensitzungen.

Bei maximaler Serverlast erhalten neue, unbekannte Clients die Meldung einer Nicht-Verfügbarkeit des Dienstes.

Weitere Informationen hier [Cookies und Session Management](https://github.com/Pzzio/EPOS/wiki/Cookie-und-Session-Management)

### Serverlast Grenze
Bezüglich der Garantie der Einhaltung der Serverlast Grenze kann nach aktuellster Erkentnnis keine absolute Gewährleistung stattfinden.
* Das **Kernproblem** besteht in der Identifikation der Endpunkte. Die IP-Adresse der Kunden kann nicht als eindeutige Identifikation der Endgeräte bzw. Endbenutzer verwendet werden, dabei spielen Techniken wie PAT eine große Rolle. Die Cookies können lediglich als *schwache virtuelle Identifikationsmethode* verwendet werden, um bei normaler Benutzung die Serverlast Grenze zu gewährleisten.
Ein gezielter Angriff ist durch den Server nicht erkennbar.

## RequestValidator

Der **`Extra Request Validator`** stellt eine Funktion für den API-Call, um den Warenkorb auszuchecken.
Dabei wird die Datenfracht der Anfrage auf valide Artikel und Extrazutaten und einen korrekt errechneten Gesamtpreis überprüft.
Dadurch wird sichergestellt, dass die Bestellung auch tatsächlich mit den internen Datensätzen der Serverapplikation übereinstimmt.

**In der Prototypphase wird noch keine serverseitige Validierung der Kundendaten durchgeführt.**