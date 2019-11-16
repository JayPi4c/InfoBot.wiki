# Kapitel 2

In diesem Kapitel befassen wir uns mit der Webhook, die es uns ermöglichen soll, die Daten, die der Arduino aufnimmt und verschicken kann weiterleitet an Google Sheets. Natürlich gibt es dafür auch Onlinedienste, aber hierbei geht es ja darum, dass wir das alles selbst machen und keine anderen Dienste benötigen.
An dieser Stelle sei also auf Posts hingewiesen, die entsprechende Dienste vorstellen und erklären:
* https://www.pushingbox.com/
* https://www.instructables.com/id/Post-to-Google-Docs-with-Arduino/
* https://www.hackster.io/detox/transmit-esp8266-data-to-google-sheets-8fc617
* https://medium.com/@varuldcube100/sht25-googlesheets-googlescript-27912740e74a

Ebenfalls sei hier einmal deutlich betont, dass der Großteil des Codes nicht von mir persönlich stammt, sondern von diesem [Blog](https://blog.peterplucinski.com/writing-to-google-sheets-using-node/) stammt. Aber auch dieser hat sich sehr an dem [Quickstart Beispiel](https://developers.google.com/sheets/api/quickstart/nodejs) von Google selbst orientiert. Ich selbst habe nur ein paar Kleinigkeiten an meine Bedürfnisse angepasst.

## Vorbereitung
Bevor wir anfangen können zu coden müssen wir erst ein paar Vorbereitungen treffen.
Beginnen wir mit dem Spreadsheet von Google. Erstellen wir unter Google Docs ein Tabellendokument und bennen die erste Zeile wie folgt:
![ExampleSheet](https://user-images.githubusercontent.com/32594337/68992287-b89b5f80-0869-11ea-9eea-cefd8640c2c6.png)

Wichtig ist nun die SpreadsheetID zu notieren. Diese lässt sich direkt aus der URL entnehmen (hier gelblich markiert):
![URL SpreadsheetID](https://user-images.githubusercontent.com/32594337/68992346-5858ed80-086a-11ea-800c-446b9e404c0e.png)

Diese ID brauchen wir später noch, um die Tabelle wieder erreichen zu können.
An dieser Stelle sei einmal auf die Grenzen von Google Sheets hingewiesen. Google Sheets erlaubt maximal 5.000.000 Zellen in einer Tabelle. Wenn wir nun im Sekundentakt neue Daten speichern wollten, dann können wir leicht nach Adam Riese überschlagen, dass wir nur knapp 20 Tage lang Daten speichern können. ((5000000 - 3) / 3 / 60s / 60min / 24h &#8776; 20 Tage; Minus 3, da wir die oberste Zeile beschriftet haben. Geteilt durch 3, da wir pro Eintrag immer drei Zellen beschreiben und dann kürzen auf Tage.) Langfristiger fürs erste sind Dateneinträge im Minutentakt. Dann reicht die Speicherkapazität für 3 Jahre und 60 Tage. ((5000000 - 3) / 3 / 60min / 24h / 365Tage &#8776; 3Jahre und 60Tage.)

### Sheets API
Nun da wir die Tabelle erstellt und die ID notiert haben müssen wir nur noch die Google Sheets API aktivieren. Hierzu besuchen wir die Website https://console.developers.google.com/ und erstellen ein neues Projekt. Nach dem erstellen klicken wir auf "APIS UND DIENSTE AKTIVIEREN" und wählen die Sheets API aus. Nun müssen wir nur noch die Credentials.json Datei erstellen, sodass wir auch unser Projekt authentifizieren können. Hierzu wählen wir links in der Navigationsbar die Anmeldedatenrubrik aus. Dort klicken wir auf Anmeldedaten erstellen und wählen "OAuth-Client-ID erstellen" aus. Bei der Auswahl wählen wir "Sonstige" und benennen es Webhook. Nach dem klicken auf erstellen gelangen wir wieder zurück zur Übersicht und können die Anmeldedaten herunterladen. Beim Speichern ist es wichtig die JSON umzubennen in "credentials.json".

### Umgebungsvariablen
Da das Projekt veröffentlicht werden soll und manche Daten nicht an die Öffentlichkeit geraten sollten (credentials.json, token.json oder SPREADSHEET_ID) bietet es sich an, diese Daten als Umgebungsvariablen einzubinden. Hierfür nutzen wir die Bibliothek dotenv. Diese braucht eine .env-Datei, in der dann die Daten gespeichert werden. token.json und credentials.json sind einzelne Dateien, die man über die .gitignore selbst "verstecken" kann. Aber die SPREADSHEET_ID ist ein einzelner String und kann in dieser .env-Datei gespeichert werden. Das sieht dann wie folgt aus: 
```
SPREADSHEET_ID=kslnakjdngfjklsndfjglnydlkjgnlisern
```

## Der Code
Nun, da wir die grundlegenden Vorbereitungen getroffen haben, können wir anfangen zu code. Also fast... wir müssen vorher noch ein paar Libraries einbinden. Da wir Serverseitig mit NodeJS arbeiten können wir diese Bibliotheken ganz einfach per npm installieren, vorrausgesetzt NodeJS und npm sind installiert. Mit ``npm init`` in der Konsole oder Shell erstellen wir in dem Ordner, in dem wir die Webhook schreiben wollen ein NodeJS-Projekt. Nun müssen wir nur noch die entsprechenden Dependencies bzw. Bibliotheken einbinden. Dies machen wir mit ``npm install googleapis@39 --save`` und ``npm install dotenv --save``. Das ``--save`` am Ende der ``npm install``-Befehle ist nicht zwingend notwendig. In neueren Nodeversionen wird diese Aktion standardmäßig ausgeführt. Dieser Befehl hat nämlich zur Folge, dass die Dependency in die package.json Datei geschrieben wird, sodass man auch woanders diese Dependencies schnell herunterladen kann.

### Imports
```javascript
require('dotenv').config();
const fs = require('fs');
const readline = require('readline');
const { google } = require('googleapis');
const http = require('http');
```
Im entrypoint müssen zuerst die Dependencies eingebunden werden. dotenv brauchen wir für die .env-Datei, fs steht für FileSystem und erlaubt es dem Skript auch auf Dateien im DateienSystem einzulesen oder auch zu speichern. Hierbei geht es vorrangig darum es zu ermöglichen die credentials.json-Datei und die token.json-Datei einzulesen. readline ermöglicht es die Konsole auszulesen und googleapis brauchen wir um die Sheetsservices nutzen zu können. Und zu guter Letzt haben wir noch die http Bibliotk eingebunden, die es ermöglicht, einen Server zu starten.

### Weitere Variablen
```javascript
// If modifying these scopes, delete token.json.
const SCOPES = ['https://www.googleapis.com/auth/spreadsheets'];
const TOKEN_PATH = 'token.json';
const SPREADSHEET_ID = process.env.SPREADSHEET_ID;
const RANGE = 'Tabellenblatt1';
// server setup
const PORT = 3000;
```
Für mehr Übersichtlichkeit und einen generischeren Code bietet es sich immer an auch Variablen zu erstellen. In diesem Fall betreffen sie die Scopes, also welche Berechtigung der Server haben soll, wo der token liegt, wie die SPREADSHEET_ID lautet, in welcher Range sich die Einträge befinden (hier nur auf das Tabellenblatt beschränkt, kann aber auch A:B für die Spalten A bis B sein) und auf welchem Port der Server laufen soll.

### Entrypoint
Der Server ist in mit NodeJS, also JavaScript geschrieben. Hier zu sehen ist der einzige Befehl, der beim Start des Node Programms ausgeführt wird. Der Rest wird komplett über Callbacks geregelt. Also lasst uns einen kleine Blick darauf werfen.
```javascript
// Load client secrets from a local file.
fs.readFile('credentials.json', (err, content) => {
    if (err) return console.log('Error loading client secret file:', err);
    // Authorize a client with credentials, then call the Google Sheets API.
    authorize(JSON.parse(content), createServerAndGoogleSheetsObj);
});
```
Was genau passiert hier? Zunächst einmal wird versucht die Datei "credentials.json" einzulesen. Das ist die Datei, die wir von der https://console.developers.google.com/ heruntergeladen hatten, wir erinnern uns. Klappt dies nicht, ist die Datei nicht da, oder liegt ein anderer Fehler vor, wird dies in der Konsole ausgegeben und das Programm bricht ab.
Andernfalls wird die Funktion authorize mit dem Inhalt der credentials-Datei, in ein JSON-Objekt umgewandelt, und dem callback ``createServerAndGoogleSheetsObj`` aufgerufen. Diesen Callback schauen wir uns etwas später an, blicken wir erst einmal auf die Funktion authorize.

### authorize-Funktion
```javascript
function authorize(credentials, callback) {
    const { client_secret, client_id, redirect_uris } = credentials.installed;
    const oAuth2Client = new google.auth.OAuth2(
        client_id, client_secret, redirect_uris[0]);
    // Check if we have previously stored a token.
    fs.readFile(TOKEN_PATH, (err, token) => {
        if (err) return getNewToken(oAuth2Client, callback);
        oAuth2Client.setCredentials(JSON.parse(token));
        callback(oAuth2Client);
    });
}
```
Aus der "credentials.json" wird nun zuerst der benötigte Inhalt ausgelesen. Mit diesem Inhalt wird dann ein oAuth2Client erstellt. Nun kann es ja sein, dass der Server nicht das erste mal gestartet wird. Das würde bedeuten, dass der Server sich schon einmal authentifiziert hat gegenüber Google und konnte einen Token schon speichern. Ist das der Fall wird dieser Token aus dem Dateisystem eingelesen und dann dem oAuth2Client übergeben. Mit diesem Client kann dann der callback, also in diesem Fall die Funktion ``createServerAndGoogleSheetsObj`` aufgerufen werden. Gibt es keine Token-Datei, die eingelesen werden kann, so muss der Token erst erstellt werden. Dazu dient die Funktion ``getNewToken``

### getNewToken-Funktion
```javascript
function getNewToken(oAuth2Client, callback) {
    const authUrl = oAuth2Client.generateAuthUrl({
        access_type: 'offline',
        scope: SCOPES,
    });
    console.log('Authorize this app by visiting this url:', authUrl);
    const rl = readline.createInterface({
        input: process.stdin,
        output: process.stdout,
    });
    rl.question('Enter the code from that page here: ', (code) => {
        rl.close();
        oAuth2Client.getToken(code, (err, token) => {
            if (err) return console.error('Error while trying to retrieve access token', err);
            oAuth2Client.setCredentials(token);
            // Store the token to disk for later program executions
            fs.writeFile(TOKEN_PATH, JSON.stringify(token), (err) => {
                if (err) console.error(err);
                console.log('Token stored to', TOKEN_PATH);
            });
            callback(oAuth2Client);
        });
    });
}
```
Hier ins Detail zu gehen würde etwas den Rahmen sprengen, aber nur kurz: Es wird ein Link generiert, der zu einer Website führt, auf der man den Server authentifizieren muss. Hat man die benötigten Berechtigungen erteilt wird im Browser ein Code angezeigt, den man in der Konsole einfügen muss. Daraus wird ein Token generiert und gespeichert, der  dann an das oAuth2Client-Objekt übergeben wird und mit diesem Client wird dann der Callback aufgerufen.

### createServerAndGoogleSheetsObj-Funktion
```javascript
function createServerAndGoogleSheetsObj(oAuth2Client) {

    const sheets = google.sheets({ version: 'v4', auth: oAuth2Client });

    const server = http.createServer((request, response) => {
        response.setHeader('Access-Control-Allow-Origin', '*');
      	response.setHeader('Access-Control-Request-Method', '*');
      	response.setHeader('Access-Control-Allow-Methods', 'OPTIONS, GET');
      	response.setHeader('Access-Control-Allow-Headers', '*');

        if (request.method === 'POST') {
            // request object is a 'stream' so we must wait for it to finish
            let body = '';
            let bodyParsed = {};
            request.on('data', chunk => {
                body += chunk;
            });
            request.on('end', () => {
                bodyParsed = JSON.parse(body);
                saveDataAndSendResponse(bodyParsed.data, sheets, response);
            });
        } else {
            // normal GET response for testing the endpoint
            response.end('Request received');
        }
    });
    server.listen(PORT, (err) => {
        if (err) {
            return console.log('something bad happened', err)
        }
        console.log(`server is listening on ${PORT}`)
    });
}
```
Ab hier wird es wieder interessant für uns. Hier wird nämlich aus dem ``oAuth2Client``-Objekt ein sheets-Objekt erstellt, mit dem dann Daten an die Tabelle geschickt oder heruntergeladen werden können. Weiterhin wird der Server erstellt, der auf unsere Anfragen hören soll, die der Arduino an unsere Webhook schickt. Die ``response.setHeader(...)``-Methoden sind dazu da, um Anfragen an den Server zu gestatten.
Nun müssen wir differenzieren. Es gibt unter anderen HTTP-POST-Requests und HTTP-GET_Requests. Die genauen Unterschiede kann ich an dieser Stelle noch nicht erklären und mir fehlen auch die Quellen, die diese Sachen gut erklären können. Ich hoffe in nächster Zeit an dieser Stelle gute Quelle folgen lassen zu können.
Für uns kommen eignetlich nur die POST-Requests in Frage, da wir auch Daten übermitteln wollen. Bekommen wir eine POST-Request müssen wir die Übertragung der Daten abwarten und können diese dann in Google Sheets speichern. Hierfür dient die Funktion ``saveDataAndSendResponse``.Diese wird erst aufgerufen, wenn die Request komplett übermittelt wurde, sodass auch die Daten komplett angekommen sind und ausgelesen wurden. Erreichen tun wir dies, indem wir dem ``'end'``-Event der request einen Listener anfügen.
Bekommen wir eine GET-Request wird diese mehr oder weniger nur abgefangen. Das Letzte, dass in dieser Funktion noch passiert ist, den Server zu starten. Dies passiert mit dem Aufruf der Methode ``listen(...)`` des server-Objekts.

### saveDataAndSendResponse-Funktion
Und abschließend unser Kernelement.
```javascript
function saveDataAndSendResponse(data, googleSheetsObj, response) {

    // data is an array of arrays
    // each inner array is a row
    // each array element (of an inner array) is a column
    let resource = {
        values: data,
    };

    googleSheetsObj.spreadsheets.values.append({
        spreadsheetId: SPREADSHEET_ID,
        range: RANGE,
        valueInputOption: 'RAW',
        resource,
    }, (err, result) => {
        if (err) {
            console.log(err);
            response.end('An error occurd while attempting to save data. See console output.');
        } else {
            const responseText = `${result.data.updates.updatedCells} cells appended.`;
            console.log(responseText);
            response.end(responseText);
        }
    });
}
```

Hier werden die Daten, die uns die POST-Request übermittelt hat mittels des sheets-Objekt an Google Sheets geschickt. Wer noch weitere Informationen haben möchte, dem sei die [Dokumentation](https://developers.google.com/sheets/api/samples/writing) von Google ans Herz gelegt. Kurz gesagt: Die Daten werden in die nächste Zeile der Tabelle eingefügt.

## Test

Nun ist der Server soweit und kann das erste Mal gestartet werden. Dies machen wir, indem wir in der Konsole ``node index.js`` eingeben. Infolge dessen wird in der Konsole ein Link geschrieben, den wir im Browser öffnen können und uns mittels Google anmelden können. Nach der erfolgreichen Anmeldung wird uns, ebenfalls im Browser, ein Code angezeigt, den wir nun kopieren und dann in die Konsole einfügen. Nach einem bestätigen des Codes mit der <kbd>&#8629;</kbd> (Enter)-Taste, wird der Server gestartet.

### GET-Request

Im Browser können wir nun die Adresse ``localhost:3000`` eingeben und erhalten folgendes Ergebnis:
![GET-Request-Example](https://user-images.githubusercontent.com/32594337/68995216-72ef8e80-088b-11ea-9547-a17820e83805.png)

### POST-Request

Für eine POST-Request müssen wir etwas weiter ausholen, schließlich wollen wir die Daten ja nach unserem Format verschicken. Wir könnten an dieser Stelle auch schon den Arduino einbinden, aber das wird in Kapitel 3 nochmal etwas genauer erklärt. Wie also testen wir die POST-Requests?
Da wir eigentlich nur den body der POST-Request testen müssen können wir ein kleines Skript in einer seperaten HTML-Datei schreiben, dass dann auf einen Knopfdruck eine POST-Request versendet. Eine mögliche HTML-Seite könnte wie folgt aussehen:
```HTML
<!DOCTYPE html>
<html lang="de" dir="ltr">
<head>
  <meta charset="utf-8">
  <title>Webhook Test</title>
  <script type="text/javascript">
    function runClick() {
      var xmlhttp = new XMLHttpRequest(); // new HttpRequest instance
      xmlhttp.open("POST", "http://localhost:3000/");
      xmlhttp.setRequestHeader("Content-Type", "application/json");
      // an array includes values in a row as follows:
      //[timestamp, temperature, humidity]
      let timestamp = new Date().getTime();
      let temperature = 20-(5-Math.random()*10);
      let humidity = 80 - (10-Math.random()*20);
      xmlhttp.send(JSON.stringify({data:[[timestamp,temperature, humidity]]}));
    }
  </script>
</head>
<body>
  <button type="button" onclick="runClick()">Test</button>
</body>
</html>
```

Auf Knopfdruck wird die Funktion ``runClick()`` ausgeführt. In dieser werden zufällig Werte generiert, die dann an den Server geschickt werden. Der timestamp ist der aktuelle unixtimestamp zum Zeitpunkt des Klickens. Weiterhin wird zufällig eine Temperatur zwischen 15 und 25 generiert und eine Luftfeuchtigkeit zwischen 70 und 90.
```json
{
   data:[
      [
         timestamp,
         temperature,
         humidity
      ]
   ]
}
```

Öffnen wir diese Seite im Browser und klicken auf den Knopf Test, dann können wir in der Konsole die Ausgabe ``3 cells appended.`` sehen. Werfen wir nun einen Blick in die Google Tabelle, dann sehen wir, dass die Daten in der Tabelle gespeichert sind:
![filledTable](https://user-images.githubusercontent.com/32594337/68995455-67519700-088e-11ea-9090-6eaa092334d5.png)