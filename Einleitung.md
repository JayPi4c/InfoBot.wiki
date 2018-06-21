# Einleitung

Was brauchen wir nun an Hardware, um dieses Projekt zu verwirklichen? (Zur Software kommen wir später.)
* 1x [Arduino UNO](https://store.arduino.cc/genuino-uno-rev3); Dieser kann natürlich auch überall woanders gekauft werden. Normalerweise sind auch Arduino Replika wie ein Elegoo o.ä. für diese Anwendung ausreichend.
* [Kabel](https://www.amazon.de/Female-Female-Male-Female-Male-Male-Steckbr%C3%BCcken-Drahtbr%C3%BCcken-bunt/dp/B01EV70C78/ref=sr_1_3?ie=UTF8&qid=1529617274&sr=8-3&keywords=Jumper+Kabel); Diese werden benötigt, um die Sensoren an den Arduino anzuschließen, damit man auch Werte hat, die es sich lohnt zu veschicken.
* [Temperatur Sensor](https://www.reichelt.de/?ARTICLE=7207&PROVID=2788&gclid=CjwKCAjwma3ZBRBwEiwA-CsblK5uIA8IASIOiXT50EWymQ-U9FCH-IfMBeO9ptiUrehLJvglT12VxBoCmbkQAvD_BwE); Ein Sensor, in diesem Beispiel verwende ich unter anderem einen Temperatur Sensor, um Werte auszulesen.
* [Raspberry Pi Zero](https://shop.pimoroni.de/products/raspberry-pi-zero-w?utm_medium=cpc&utm_source=googlepla&variant=31414253768&gclid=CjwKCAjwma3ZBRBwEiwA-CsblB52UFHSP6nnkMn3UdoP-dqFAaVvqp8q8ErddYCTYCrdZYX93KF83RoCXjIQAvD_BwE); Auf diesem soll das Java-Programm laufen, dass die Werte vom Arduino ausließt und dann an Twitter verschickt und auch die Twitternachfragen verarbeiten kann.
* [USB-Kabel](https://www.amazon.de/dp/B00NH13DV2/ref=asc_df_B00NH13DV253344115/?tag=googshopde-21&creative=22398&creativeASIN=B00NH13DV2&linkCode=df0&hvadid=204420027984&hvpos=1o1&hvnetw=g&hvrand=8363323334338998489&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9043709&hvtargid=pla-490647421672&th=1&psc=1); Dieses sollte in den meisten Fällen schon vorhanden sein, da man sonst auch eigentlich gar nicht den Arduino programmieren kann.

Der Aufbau sollte dann ungefähr wie folgt aussehen:
[BILD]

In der Theorie sollte es am Ende folgendermaßen laufen:
Der Arduino nimmt die Werte auf und schickt diese über den Serialport an den Raspberry Pi und dieser kann dann die Werte verarbeiten und bei Twitter verschicken. Weiterhin soll der Raspberry Pi auch Anfragen von Twitter verarbeiten können und dann darauf antworten können.

(Zu dem Zeitpunkt, an dem ich dieses Eintrag schreibe habe ich noch gar keine Tests mit dem Raspberry Pi gemacht, sondern nur das Programm auf einen Ubuntu Rechner am laufen gehabt. Dem entsprechend kann ich aktuell auch keine Prognosen zu dem Pi machen und hoffe nur, dass es alles am Ende auch wirklich funktioniert.)