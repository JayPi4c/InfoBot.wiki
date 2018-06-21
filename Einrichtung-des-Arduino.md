# Einrichtung des Arduino

## Hardware

Zunächst muss der Sensor an den Arduino angeschlossen werden. Hierbei muss auf die korrekte Polung geachtet werden. Bei dem Dallas Temp Sensor ist es wichtig, dass der VCC Port bei 5V und nicht bei 3.3V angeschlossen wird, da der Sensor sonst nicht genug Strom bekommt, um zu arbeiten. (Mir hat das schon einige Nerven gekostet -_-)

Es können natürlich auch beliebig viele Sensoren an den Arduino angeschlossen und ausgelesen werden. Das Prinzip ist in den meisten Fällen das selbe und kann für jeden Sensor leicht angepasst werden.

## Software

Es empfiehlt sich immer erst einmal die Sensoren auszutesten, damit man weiß, wie sie funktionieren. Ich persönlich lasse mir immer erst einmal die Werte im Serial Monitor ausgeben. Dies bietet mir direkt zwei Vorteile: 
1. Man weiß, dass der Sensor garantiert vertrauenswürdige Werte liefert und
2. man hat direkt den Code, um den Sensor auszulesen.


[Beispielcode für Dallas Temp Sensor]

Den Code der verschiedenen Sensoren zusammenzufassen sollte keine Herausforderung darstellen. Dem Entsprechend muss nur noch der Code geschrieben werden, der die Kommunikation über den Serialport ermöglicht.
Hierbei steht die `serialEvent()` Funktion im Vordergrund. Diese wird immer in der `loop()` Funktion aufgerufen, wenn ein Event an dem Serialport geschieht, beispielsweise, wenn eine Nachricht über den Serialport an den Arduino übertragen wird. Hierdurch kann von dem Javaprogramm auf dem Raspberry Pi ein Event auf dem Arduino ausgelöst werden und immer auf Anfrage eine Nachricht an das Javaprogramm gesendet werden.
Ich habe mich im Zusammenhang dazu entschieden, dass ich die Nachrichten und Messwerte im JSON-Format übertragen wollte. Dies macht es für schließlich auch einfacher, mehrer Sensoren bzw. ihre Werte zu verschicken. Hierfür bietet es sich an, die ??ArduinoJSON?? library zu nutzen, die es sehr einfach macht, eine JSON-Datei auf dem Arduino zu erstellen und zu füllen.