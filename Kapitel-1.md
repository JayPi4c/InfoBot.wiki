# Kapitel 1

Einrichtung des Arduinos.

## Hardware

Zunächst muss der Sensor an den Arduino angeschlossen werden. Hierbei muss auf die korrekte Polung geachtet werden. Bei dem Dallas Temp Sensor ist es wichtig, dass der VCC Port bei 5V und nicht bei 3.3V angeschlossen wird, da der Sensor sonst nicht genug Strom bekommt, um zu arbeiten. (Mir hat das schon einige Nerven gekostet -_-)

Es können natürlich auch beliebig viele Sensoren an den Arduino angeschlossen und ausgelesen werden. Das Prinzip ist in den meisten Fällen das selbe und kann für jeden Sensor leicht angepasst werden.

## Software

Es empfiehlt sich immer erst einmal die Sensoren auszutesten, damit man weiß, wie sie funktionieren. Ich persönlich lasse mir immer erst einmal die Werte im Serial Monitor ausgeben. Dies bietet mir direkt zwei Vorteile: 
1. Man weiß, dass der Sensor garantiert vertrauenswürdige Werte liefert und
2. man hat direkt den Code, um den Sensor auszulesen.

Für meinem Temperatursensor kann man aus dem in der Arduino IDE integriertem Bibliotheksverwaltungsprogramm die Library herunterladen und damit Beispielprogramme öffnen.

Die Library bietet zum Beispiel das Beispielprogramm "Simple"
```C++
// Include the libraries we need
#include <OneWire.h>
#include <DallasTemperature.h>

// Data wire is plugged into port 2 on the Arduino
#define ONE_WIRE_BUS 2

// Setup a oneWire instance to communicate with any OneWire devices (not just Maxim/Dallas temperature ICs)
OneWire oneWire(ONE_WIRE_BUS);

// Pass our oneWire reference to Dallas Temperature. 
DallasTemperature sensors(&oneWire);

/*
 * The setup function. We only start the sensors here
 */
void setup(void)
{
  // start serial port
  Serial.begin(9600);
  Serial.println("Dallas Temperature IC Control Library Demo");

  // Start up the library
  sensors.begin();
}

/*
 * Main function, get and show the temperature
 */
void loop(void)
{ 
  // call sensors.requestTemperatures() to issue a global temperature 
  // request to all devices on the bus
  Serial.print("Requesting temperatures...");
  sensors.requestTemperatures(); // Send the command to get temperatures
  Serial.println("DONE");
  // After we got the temperatures, we can print them here.
  // We use the function ByIndex, and as an example get the temperature from the first sensor only.
  Serial.print("Temperature for the device 1 (index 0) is: ");
  Serial.println(sensors.getTempCByIndex(0));  
}
```

In diesem Programm wird vorausgesetzt, dass der Temperatur Sensor an dem Digitalport 2 am Arduino angeschlossen ist. Startet man nun den Serialmonitor, so wird einem ca. im Sekundentakt die Temperatur am Ort des Sensors auf dem Bildschirm angezeigt. Die Geschwindigkeit können wir in diesem Fall leider nicht steigern, weil der Sensor mit einer Rate von 1Hz arbeitet und deshalb maximal 1x pro Sekunde einen Wert ausgeben kann. Allerdings können wir das Programm verlangsamen, indem wir irgendwo in der `loop()` Funktion ein `delay(milliseconds);` einbauen, dass dann denn Verlauf des Programms immer für die Zeit an Millisekunden, die der Funktion übergeben wurden, anhalten lässt.

Den Code der verschiedenen Sensoren zusammenzufassen sollte keine Herausforderung darstellen. Um die Werte der Sensoren leichter verschicken zu können, habe Ich mich dazu entschieden, die Werte in einer JSON-Datei zu speichern und auch so zu verschicken. Auch hier bietet die Bibliothekverwaltung der Arduino IDE eine Library an, die das sehr einfach macht. Ich habe mich für die "ArduinoJson" Library von Benoit Blanchont entschieden. Wieder ein kurzer Blick in die Beispielprogramme und die Funktionsweise der Library ist klar: Es muss ein Objekt erstellt werden, welches dann die Werte speichert und diese auch in einen String umwandeln kann, damit man die Datei auch über den Serialport verschicken kann.






Dem Entsprechend muss nur noch der Code geschrieben werden, der die Kommunikation über den Serialport ermöglicht.
Hierbei steht die `serialEvent()` Funktion im Vordergrund. Diese wird immer in der `loop()` Funktion aufgerufen, wenn ein Event an dem Serialport geschieht, beispielsweise, wenn eine Nachricht über den Serialport an den Arduino übertragen wird. Hierdurch kann von dem Javaprogramm auf dem Raspberry Pi ein Event auf dem Arduino ausgelöst werden und immer auf Anfrage eine Nachricht an das Javaprogramm gesendet werden.
Ich habe mich im Zusammenhang dazu entschieden, dass ich die Nachrichten und Messwerte im JSON-Format übertragen wollte. Dies macht es für schließlich auch einfacher, mehrer Sensoren bzw. ihre Werte zu verschicken. Hierfür bietet es sich an, die ArduinoJson library zu nutzen, die es sehr einfach macht, eine JSON-Datei auf dem Arduino zu erstellen und zu füllen.