Bei Aufgabe 4 soll ein _Get_ auf `/image/all` und ein _Delete_ auf `/image` implementiert werden.
Das Get soll dabei lediglich die Liste `images_taskOptional` als Json Array zurückgeben.
Das Delete soll ein Bild löschen. Dies gilt zum einen für das `ImageData` Objekt in der Liste `images_taskOptional`, als auch für die eigentliche Bilddatei. Das zu löschende Bild kann über die `imageId` identifiziert und den Query Parametern entnommen werden. Zum löschen der Bilddatei wird der `imagePath` benötigt.

Ähnliche wie bei Aufgabe 2 kann der Foto Ordner für Aufgabe 4 zurückgesetzt werden. Im Anschluss bitte die Seite neu laden.

## Nützliche Funktionen

## Requests handling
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