# Kapitel 1

In diesem ersten Kapitel befassen wir uns mit der Einrichtung des Arduinos. Hierbei wird alles behandelt, was der Arduino für das Projekt können muss. Zuerst schauen wir uns an, wie wir die Werte der angeschlossenen Sensoren auslesen können und schauen im zweiten Schritt, wie man Date per WiFi verschicken kann. Abschließend wird erklärt, wie man diese beiden Programme zusammenfassen kann, um Daten vom Arduino zu einen Webserver zu schicken.

## Hardware

Zunächst müssen die Sensoren an den Arduino angeschlossen werden. Wie schon in den Anforderungen erwähnt, kommt prinzipiell jeder Sensor für dieses Projekt in Frage. Ich verwende hier nur einen Luftfeuchtigkeits- und einen Temperatursensor, da man sich bei den Werte direkt etwas vorstellen kann. Die Echtzeituhr habe ich dem Arduino nur hinzugefügt, weil ich das Modul noch über hatte und sich mit dieser auch das Prinzip des Auslesens zeigen lässt. Der Zeitstempel muss selbstverständlich nicht aufgezeichnet werden und schon gar nicht vom Arduino selbst, das kann man genauso gut mit dem Sever machen, wenn die Daten ankommen. Aber da ich es nur zu meiner Unterhaltung mache ist mir das einerlei.

Es können natürlich auch beliebig viele Sensoren an den Arduino angeschlossen und ausgelesen werden. Das Prinzip ist in den meisten Fällen das selbe und kann für jeden Sensor leicht angepasst werden.

## Software
Wie schon eingangs erwähnt unterteilt sich die Software in 3 Unterkapitel: 
1. Auslesen und anzeigen der Sensorwerte
2. Verbinden des Arduino WiFi mit einem Netzwerk und senden von POST-Requests mit Inhalt
3. Aufnehmen von Sensorwerten und verschicken über das Netzwerk mittels einer POST-Request


### Kapitel 1.1:

Vorrausgesetzt, die Sensoren sind alle richtig angeschlossen, so können wir mit dem Coden anfangen:

Zuerst müssen die Bibliotheken eingebunden und globalen Variablen erstellt werden. Die Bibliotheken kann man in der Arduino IDE über die Bibliothekenverwaltung selbst herunterladen oder man sucht sich sie vom Anbieter des Vertrauens (viele Bibliotheken sind auch auf GitHub zu finden).
```cpp
#include <Adafruit_Sensor.h>
#include <DHT.h>
#include <DHT_U.h>
#include <Wire.h>
#include <DS3231.h>


// temp & humid sensor
#define DHTPIN 2
#define DHTTYPE    DHT11
DHT_Unified dht(DHTPIN, DHTTYPE);

//RTC
DS3231 clock;
RTCDateTime dt;


const uint32_t delayMS = 10000;
```
Die Konstante `const uint32_t delayMS = 10000;` brauchen wir später, damit das Skript für 10 Sekunden pausiert. 10 Sekunden sind frei gewählt, es hätten auch 5 Sekunden oder 10 Stunden sein können. Unter 1 Sekunde sollte man die Pause aber nicht setzten, da, zumindest in meinem Fall der Luftfeuchtigkeitssensor mit einer Frequenz von 1Hz läuft, was dafür sorgt, dass er nur im Sekundentakt Werte liefern kann.

Beginnen wir nun mit der `setup()`-Funktion:
```cpp
void setup() {
  Serial.begin(9600);
  dht.begin();
  // Print temperature sensor details.
  sensor_t sensor;
  dht.temperature().getSensor(&sensor);
  Serial.println(F("------------------------------------"));
  Serial.println(F("Temperature Sensor"));
  Serial.print  (F("Sensor Type: ")); Serial.println(sensor.name);
  Serial.print  (F("Driver Ver:  ")); Serial.println(sensor.version);
  Serial.print  (F("Unique ID:   ")); Serial.println(sensor.sensor_id);
  Serial.print  (F("Max Value:   ")); Serial.print(sensor.max_value); Serial.println(F("°C"));
  Serial.print  (F("Min Value:   ")); Serial.print(sensor.min_value); Serial.println(F("°C"));
  Serial.print  (F("Resolution:  ")); Serial.print(sensor.resolution); Serial.println(F("°C"));
  Serial.println(F("------------------------------------"));
  // Print humidity sensor details.
  dht.humidity().getSensor(&sensor);
  Serial.println(F("Humidity Sensor"));
  Serial.print  (F("Sensor Type: ")); Serial.println(sensor.name);
  Serial.print  (F("Driver Ver:  ")); Serial.println(sensor.version);
  Serial.print  (F("Unique ID:   ")); Serial.println(sensor.sensor_id);
  Serial.print  (F("Max Value:   ")); Serial.print(sensor.max_value); Serial.println(F("%"));
  Serial.print  (F("Min Value:   ")); Serial.print(sensor.min_value); Serial.println(F("%"));
  Serial.print  (F("Resolution:  ")); Serial.print(sensor.resolution); Serial.println(F("%"));
  Serial.println(F("------------------------------------"));

  clock.begin();
  //clock.setDateTime(__DATE__, __TIME__);
}
```
Hier initialisieren wir sowohl den Serial-Port des Arduinos, als auch die Sensoren und die Echtzeituhr. Nach dem Initialisieren des Sensors werden Informationen über eben diesen Sensor via des Serial-Ports ausgegeben. Unter anderem der Name des Sensors, die ID und die Auflösung. Weiterhin wird auch die Echtzeituhr initialisiert. Die letzte Anweisung: 
```cpp
//clock.setDateTime(__DATE__, __TIME__);
```
ist auskommentiert, da die Uhr nicht bei jedem reset des Arduinos auf das Datum gestellt werden soll, an dem das Programm kompiliert wurde. Nichtsdestotrotz sollte man diese Anweisung mindestens einmal ausgeführt haben, damit die Uhr die richtige Zeit gespeichert hat. (Natürlich besteht eine leichte Latenz zwischen dem Zeitpunkt, wann die Variablen gesetzt werden und wann der Command ausgeführt wird, was dafür sorgt, dass die EZU etwas hinterher läuft, aber für unsere Zwecke ist das vollkommen ausreichend. Wie gesagt, Zeitpunkt auf dem Server setzten wäre eine gute Alternative.)

Kommen wir nun zum Zauber des Programms: Das Auslesen der Sensoren.
```cpp
void loop() {
  // Delay between measurements.
  delay(delayMS);
  // Get temperature event and print its value.
  sensors_event_t event;
  dht.temperature().getEvent(&event);
  if (isnan(event.temperature)) {
    Serial.println(F("Error reading temperature!"));
  }
  else {
    Serial.print(F("Temperature: "));
    Serial.print(event.temperature);
    Serial.println(F("°C"));
  }
  // Get humidity event and print its value.
  dht.humidity().getEvent(&event);
  if (isnan(event.relative_humidity)) {
    Serial.println(F("Error reading humidity!"));
  }
  else {
    Serial.print(F("Humidity: "));
    Serial.print(event.relative_humidity);
    Serial.println(F("%"));
  }

  dt = clock.getDateTime();
  Serial.print("unixtime: ");
  Serial.println(dt.unixtime-(24L*60L*60L));
}
```

Die `void loop()`-Funktion wird beim Arduino immer wiederholt, also der Code, der in dieser Funktion steht wird repitiv abgehandelt, wohingegen der Code aus der `void setup()`-Funktion nur einmal ausgeführt wird.

Wir beginnen mit einer Pause von 10 Sekunden, um uns erstens nicht den Serial-Monitor komplett volllaufen zu lassen und zweitens, um die Frequenz der Sensoren gewähleisten zu können. Im nächsten Schritt werden die Sensoren ausgelesen und falls ein Wert ermittelt werden konnte, wird dieser in den Serial-Monitor geschrieben. Dies passiert für den Luftfeuchtigkeits- sowie den Temperatursensor. Abschließend wird die EZU ausgelesen und die Unixzeit ebenfalls ausgegeben. (Da die Bibliothek, die ich benutze, einen Fehler in der Berechnung der Unixzeit macht und immer einen Tag vorraus ist, muss ich eine Konstate Zeit immer abrechnen, was durch `-(24L*60L*60L)` gemacht wird.)

Nachdem man das Programm nun kompiliert und hochgeladen hat, kann man sich das Ergebnis im Serial-Monitor ansehen:

![chapter1_1](https://user-images.githubusercontent.com/32594337/75608307-b4d0d780-5afe-11ea-9e85-eeda9a1ecc28.png)


### Kapitel 1.2

Nun da wir die Werte mit dem Arduino messen können müssen wir diese irgenwie speichern können. Da wir später noch vorhaben, einen server mit Node.js zu schreiben, der noch sehr viel mehr Sachen mit unseren Daten anstellen kann, bietet es sich an, die Daten an einen Node.js Server zu schicken. Dies geschieht mittels WiFi. Ich werde hierfür einen Arduino Uno WiFi verwenden, aber auch jedes andere WiFi-Modul sollte die Aufgabe erfüllen könnnen. Jedoch wird sich wahrscheinlich der Code für jedes Modul etwas verändern.

Bevor wir aber anfangen können, den Arduino Werte an einen Server schicken zu lassen, muss erst der Server geschrieben werden. Ich werde hier nicht groß darauf eingehen, da im zweiten Kapitel der Server umfangreich beschrieben wird und im dritten Kapitel die ersten beiden Kapitel nochmals zusammengefasst und mögliche Schwierigkeiten erklärt und gelöst. Entsprechend gehe ich hier auch nicht weiter darauf ein, wie man mittels Node  und npm einen Server schreibt.
```javaScript
const express = require('express');
const bodyParser = require('body-parser');

const PORT = 31415;

const app = express();
app.use(bodyParser.urlencoded({
  extended: true
}));

app.post('/', function(req, res) {
  console.log('got Data:')
  let arg1 = req.body.arg1;
  let arg2 = req.body.arg2;
  console.log('arg1: ' + arg1 + ' | arg2: ' + arg2);
  res.send('Thanks from Server');
});

app.listen(PORT, () =>
  console.log(`listening on port ${PORT}`));
```
Was für uns hier aber von Bedeutung ist, ist wie die Daten beim Server ankommen müssen: Wir sehen, dass der Sever die Daten als `urlencoded` erwartet und dass die Variablen die Namen arg1 und arg2 haben müssen. Das bedeutet für uns. dass wir irgendwo im Arduino-Code die Zeile `String postData = "arg1=value1&arg2=value2";` haben müssen.

Bevor wir nun hier mit dem Code durchstarten möchte ich an dieser Stelle nochmals ausdrücklich darauf hinweisen, dass der Code für speziell dieses Programm zum verbinden mit einem Netzwerk nicht von mir stammt, sondern aus dem Beispielprogramm zur Bibliothek von Tom Igoe.

Beginnen wir auch hier wieder mit den Bibliotheken und den globalen Variablen:
```cpp
#include <ArduinoHttpClient.h>
#include <WiFiNINA.h>
#include "arduino_secrets.h"

///////please enter your sensitive data in the Secret tab/arduino_secrets.h
/////// Wifi Settings ///////
char ssid[] = SECRET_SSID;
char pass[] = SECRET_PASS;

IPAddress server(192,168,178,24);
int port = 31415;

WiFiClient wifi;
HttpClient client = HttpClient(wifi, server, port);
int status = WL_IDLE_STATUS;
```

Da wir uns mit einem WiFi-Netzwerk verbinden müssen wir uns bei diesem authentifizieren. Die geschieht über ein Passwort, welches aus Sicherheitsgründen niemals hardcoded im Code stehen sollte, sondern immer in einer separate Datei oder als Umgebungsvariable gespeichert.

Ich habe mich für eine separate Datei entschieden. Diese sieht folgendermaßen aus:
```cpp
#define SECRET_SSID "YOUR_SSID"
#define SECRET_PASS "YOUR_PASSWORD"
```

Weiterhin muss der Port des Servers bekannt sein, was wir in unserem Fall aus dem Code des Servers auslesen können und die IP-Adress des Servers. Diese kann man auf verschiedene Wege herausfinden:

Entweder über die Website des Routers:

![NetworkIP](https://user-images.githubusercontent.com/32594337/75608608-56f1bf00-5b01-11ea-9421-9d42df74ce83.png)

oder auf einem Linux-Rechner mit dem `ip`-Befehl.

```cpp
void setup() {
  Serial.begin(115200);
  while ( status != WL_CONNECTED) {
    Serial.print("Attempting to connect to Network named: ");
    Serial.println(ssid);                   // print the network name (SSID);

    // Connect to WPA/WPA2 network:
    status = WiFi.begin(ssid, pass);
  }

  // print the SSID of the network you're attached to:
  Serial.print("SSID: ");
  Serial.println(WiFi.SSID());

  // print your WiFi shield's IP address:
  IPAddress ip = WiFi.localIP();
  Serial.print("IP Address: ");
  Serial.println(ip);
}
```
In der `setup()`-Funktion wird versucht sich mit dem Netzwerk zu verbinden und der Serial-Monitor initialisiert. Sobald dies geglückt ist, wird im Monitor die eigene IP-Adresse ausgegeben.

In der nun folgenden `loop()`-Funktion wird die POST-Request erstellt und die Daten nach dem entsprechenden Format in diese eingebunden, sodass die Daten erfolgreich vom Server ausgelesen werden können.
```cpp
void loop() {
  Serial.println("making POST request");
  String contentType = "application/x-www-form-urlencoded";
  String postData = "arg1=value1&arg2=value2";

  client.post("/", contentType, postData);

  // read the status code and body of the response
  int statusCode = client.responseStatusCode();
  Serial.print("Status code: ");
  Serial.println(statusCode);
  String response = client.responseBody();
  Serial.print("Response: ");
  Serial.println(response);

  Serial.println("Wait 30 seconds");
  delay(30000);
}
```
Um zu verifizieren, dass die Daten auch angekommen sind, schickt der Server eine Antwort an den Arduino zurück. Dieser gibt die Antwort dann im Monitor aus. Nach der erfolgreichen Kommunikation wird eine 30 sekündige Pause eingelegt, um den Server nicht mit Anfragen zu überhäufen.

Wenn man nun alles richtig kompiliert und hochgeladen hat, dann kann man im Serial-Monitor folgendes sehen:
![SerialAnswerServer](https://user-images.githubusercontent.com/32594337/75608799-17c46d80-5b03-11ea-835f-d5ab31f75fcf.png)

Und in der Ausgabe des Servers folgendes:
![ServerOutput](https://user-images.githubusercontent.com/32594337/75608814-2dd22e00-5b03-11ea-85a2-38ec0af8276e.png)

### Abschluss

Um nun die gemessenen Daten vom Arduino an den Server zu schicken, müssen wir nur noch diese Programme verschmelzen und erhalten die Möglichkeit, Daten mit dem Arduino aufzunehmen und diese an einen Server zu schicken, der diese dann auf vielseitige Weise verarbeiten kann.

Schauen wir uns hierzu zunächst kurz den Server an, der die Daten empfängt:
```javascript
const express = require('express');
const bodyParser = require('body-parser');

const PORT = 31415;

const app = express();
app.use(bodyParser.urlencoded({
  extended: true
}));

app.post('/', function(req, res) {
  console.log('got Data:')
  let temp = req.body.temp;
  let humid = req.body.humid;
  let time = req.body.time;
  console.log('temp: ' + temp + ' | humid: ' + humid + ' @ ' + time);
  res.send('Thanks from Server');
});

app.listen(PORT, () =>
  console.log(`listening on port ${PORT}`));
```

Wie wir sehen, braucht unser Arduino eine POST-Request mit einer Variable `temp`, einer Variable `humid` und einer Variable `time`. Ich habe den Server an die Sensoren und Module angepasst, die ich auch schon in Kapitel 1.1 benutzt habe, du musst das dann entsprechend an deine Gegebenheiten anpassen.

Nun müssen wir nur noch die Arduino-Programmen zusammenführen und schon sind wir fertig, also los:

```cpp
//#define DEBUG

// wifi imports
#include <ArduinoHttpClient.h>
#include <WiFiNINA.h>
#include "arduino_secrets.h"

// Sensor Imports
#include <Adafruit_Sensor.h>
#include <DHT.h>
#include <DHT_U.h>
#include <Wire.h>
#include <DS3231.h>


///////please enter your sensitive data in the Secret tab/arduino_secrets.h
/////// Wifi Settings ///////
char ssid[] = SECRET_SSID;
char pass[] = SECRET_PASS;

IPAddress server(192, 168, 178, 24);
int port = 31415;

WiFiClient wifi;
HttpClient client = HttpClient(wifi, server, port);
int status = WL_IDLE_STATUS;


/////// Sensor Settings ///////

// temp & humid sensor
#define DHTPIN 2
#define DHTTYPE    DHT11
DHT_Unified dht(DHTPIN, DHTTYPE);

//RTC
DS3231 clock;


void setup() {
  Serial.begin(115200);

  //-------Begin Sensor init-------//

  dht.begin();
  // Print temperature sensor details.
  sensor_t sensor;
  dht.temperature().getSensor(&sensor);
  Serial.println(F("------------------------------------"));
  Serial.println(F("Temperature Sensor"));
  Serial.print  (F("Sensor Type: ")); Serial.println(sensor.name);
  Serial.print  (F("Driver Ver:  ")); Serial.println(sensor.version);
  Serial.print  (F("Unique ID:   ")); Serial.println(sensor.sensor_id);
  Serial.print  (F("Max Value:   ")); Serial.print(sensor.max_value); Serial.println(F("°C"));
  Serial.print  (F("Min Value:   ")); Serial.print(sensor.min_value); Serial.println(F("°C"));
  Serial.print  (F("Resolution:  ")); Serial.print(sensor.resolution); Serial.println(F("°C"));
  Serial.println(F("------------------------------------"));
  // Print humidity sensor details.
  dht.humidity().getSensor(&sensor);
  Serial.println(F("Humidity Sensor"));
  Serial.print  (F("Sensor Type: ")); Serial.println(sensor.name);
  Serial.print  (F("Driver Ver:  ")); Serial.println(sensor.version);
  Serial.print  (F("Unique ID:   ")); Serial.println(sensor.sensor_id);
  Serial.print  (F("Max Value:   ")); Serial.print(sensor.max_value); Serial.println(F("%"));
  Serial.print  (F("Min Value:   ")); Serial.print(sensor.min_value); Serial.println(F("%"));
  Serial.print  (F("Resolution:  ")); Serial.print(sensor.resolution); Serial.println(F("%"));
  Serial.println(F("------------------------------------"));

  clock.begin();
  //clock.setDateTime(__DATE__, __TIME__);
  //-------End Sensor init-------//

  //-------Begin WiFi init-------//

  while ( status != WL_CONNECTED) {
    Serial.print("Attempting to connect to Network named: ");
    Serial.println(ssid);                   // print the network name (SSID);

    // Connect to WPA/WPA2 network:
    status = WiFi.begin(ssid, pass);
  }

  // print the SSID of the network you're attached to:
  Serial.print("SSID: ");
  Serial.println(WiFi.SSID());

  // print your WiFi shield's IP address:
  IPAddress ip = WiFi.localIP();
  Serial.print("IP Address: ");
  Serial.println(ip);

  //-------End WiFi init-------//
}
```

Wie man sieht sind die Zeilen aus beiden Kapiteln einfach nur zusammen kopiert worden. An dieser Stelle ist nichts weiter zu tun, als die Variablen zu erstellen und zu initialisieren. Was dem geschulten Auge allerdings auffallen wird, ist, dass ganz zu beginn die neue Zeile `#define DEBUG` auskommentiert ist. Auf diesen Code-Schnipsel werde ich in der `loop()`-Funktion jetzt nochmal genauer eingehen.
```cpp
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  Serial.println("making POST request");
  String contentType = "application/x-www-form-urlencoded";
#ifdef DEBUG
  String postData = getDataDebug();
#else
  String postData = getData();
#endif

  client.post("/", contentType, postData);

  // read the status code and body of the response
  int statusCode = client.responseStatusCode();
  Serial.print("Status code: ");
  Serial.println(statusCode);
  String response = client.responseBody();
  Serial.print("Response: ");
  Serial.println(response);
  digitalWrite(LED_BUILTIN, LOW);

  Serial.println("Wait 60 seconds");
  delay(60000);
}
```

Denn auch in der `loop()` hat es eine kleine Änderung gegeben. Erstens wurde die Standard-LED mit eingebunden, und zwar auf die Weise, dass sie immer dann leuchtet, wenn der Arduino die Daten sammelt und mit dem Server kommuniziert. Und auch die Pausezeit wurde auf eine Minute erhöht, da wir nun im Minutentakt Daten erheben möchten. In einem folgenden Kapitel wird die Entscheidung auf den Minutentakt noch begründet, also bleibt dran.

Das wirklich interessante für uns sind aber diese Zeilen:
```cpp
#ifdef DEBUG
  String postData = getDataDebug();
#else
  String postData = getData();
#endif
```
Und hier kommen wir auch wieder auf die eingangs erwähnte Zeile `#define DEBUG` zurück. Hierbei mache ich gebrauch vom Präprozessor. Dieser wird beispielsweise genutzt, um die richtige Bibliothek für ein Program zu laden (64-Bit Version für einen 64-Bit Rechner, sonst eine 32-Bit Version). Ich in diesem Fall nutze es, um einen Debug-modus starten zu können. Speziell hierbei möchte ich eigentlich nicht immer eine Ausgabe der Sensoren im Serial-Monitor haben, aber zu debuggen ist das doch ganz praktisch, also was mache ich? Richtig, ich habe mir zwei Funktionen definert, die beide das selbe Ergebnis zurück geben, die eine allerdings auch einen detailierten Output im Serial-Monitor generiert.

```cpp
String getDataDebug() {
  // Get temperature event and print its value.
  sensors_event_t tempEvent;
  dht.temperature().getEvent(&tempEvent);
  if (isnan(tempEvent.temperature)) {
    Serial.println(F("Error reading temperature!"));
  }else {
    Serial.print(F("Temperature: "));
    Serial.print(tempEvent.temperature);
    Serial.println(F("°C"));
  }
  // Get humidity event and print its value.
  sensors_event_t humidEvent;
  dht.humidity().getEvent(&humidEvent);
  if (isnan(humidEvent.relative_humidity)) {
    Serial.println(F("Error reading humidity!"));
  }else {
    Serial.print(F("Humidity: "));
    Serial.print(humidEvent.relative_humidity);
    Serial.println(F("%"));
  }

  RTCDateTime dt;
  dt = clock.getDateTime();
  Serial.print("unixtime: ");
  Serial.println(dt.unixtime);


  String result = "";
  result.concat(F("temp="));
  result.concat(tempEvent.temperature);
  result.concat(F("&humid="));
  result.concat(humidEvent.relative_humidity);
  result.concat(F("&time="));
  result.concat(dt.unixtime-(24L*60L*60L));
  return result;
}

String getData() {
  sensors_event_t tempEvent;
  sensors_event_t humidEvent;
  dht.temperature().getEvent(&tempEvent);
  dht.humidity().getEvent(&humidEvent);
  RTCDateTime dt;
  dt = clock.getDateTime();
  String result = "";
  result.concat(F("temp="));
  result.concat(tempEvent.temperature);
  result.concat(F("&humid="));
  result.concat(humidEvent.relative_humidity);
  result.concat(F("&time="));
  result.concat(dt.unixtime-(24L*60L*60L));
  return result;
}
```

Möchte ich nun auch detailierten Output über die Sensoren im Serial-Monitor haben, so kann ich auch das `#define DEBUG` wieder in den Code einbinden und schon wird mir genauestens Bericht erstattet. Natürlich kann man das selbe auch mit einer booleschen Variable und entsprechenden `if`-Bedingungen erreichen, aber irgendwie finde ich das so cooler.

Auch hier können wir wieder den Serial-Monitor und den Output des Servers überprüfen und kommen zu dem Ergebnis:
![chapter1SerialMonitor](https://user-images.githubusercontent.com/32594337/75609227-067d6000-5b07-11ea-9eb6-b6c8920428cc.png)

![NodeServerOutput](https://user-images.githubusercontent.com/32594337/75609232-11d08b80-5b07-11ea-903c-5af7bfb411cf.png)

Es hat funktioniert!