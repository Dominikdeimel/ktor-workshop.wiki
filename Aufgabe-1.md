Bei Aufgabe 1 soll ein _Get_ auf `/image` implementiert werden, wobei Bilder anhand eines gegebene Strings gefiltert werden sollen. Der String soll den _Query Parametern_ entnommen werden. Der entsprechende Parameter heißt `search_param`.
Innerhalb des Frontends kann unter _Aufgabe 1_ eine Zeichenkette eingeben werden. Als Response wird ein Json Array, mit `ImageData` Objekten erwartet. Für jedes passende Bild wird ein entsprechendes `ImageData` Objekt benötigt. Um zu überprüfen ob ein String in einer Zeichenkette vorhanden ist, kann die Methode `contains` genutzt werden.

Ein `ImageData` Objekt besitzt dabei folgenden Aufbau:
```javascript
{
imageId: 1,
imageName: "Desert.jpg",
imagePath: "image/..."
}
```
Dabei sollen alle Bilder zurückgegeben, bei denen der `imageName` den String `search_param` enthält.

## Nützliche Funktionen 

### Requests handling
```kotlin
get("/<route>"){}
post("/<route>"){}
delete("/<route>"){}
```
Für mehr Informationen siehe [Simple Routing](https://ktor.io/quickstart/guides/api.html#simple-routing)

### Query parameters
```kotlin
// Getting an Id from query parameters
val queryParameters: Parameters = call.request.queryParameters
val id = queryParameters["id"] ?: -1 //Elvis Operator -> -1 falls id nicht gefunden wird
```
Für mehr Informationen siehe [Get Query Params](https://ktor.io/servers/calls/requests.html#get)

### Convert to JSON
```kotlin
val gson_pretty = GsonBuilder().setPrettyPrinting().create() // Bereits in der Application.kt implementiert!

// Konvertiertung von z.B. einer Liste in JSON
val exampleList = listOf<Int>(1,2,3)
val listAsJson = gson_pretty.toJson(exampleList)

```
### Response
```kotlin
call.response(<data>) // data kann hier beispielsweise für ein JSON Objekt stehen
```
Für mehr Informationen siehe [Sending Response Content](https://ktor.io/servers/calls/responses.html#sending-response-content)