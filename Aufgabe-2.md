Bei Aufgabe 2 soll ein _Post_ auf `/image` implementiert werden, wobei ein Bild umbenannt werden soll. Die benötigten Informationen müssen diesmal dem _Request Body_ entnommen und besitzen die folgende Struktur:
```javascript
{
imageId: 2,
newImageName: "newName"
}
```
Die ursprüngliche Dateiendung wird bereits im Frontend an den `newImageName` angefügt. Zum parsen der Informationen muss zudem eine _Data Class_ angelegt werden. Sobald alle Informationen bereitstehen, soll die entsprechende Bilddatei umbenannt werden. Die Liste `images_task2` muss ebenfalls angepasst werden. 
Das Frontend erwartet die komplette aktualisierte Liste von `ImageData` Objekten als JSON Array.

Mit Hilfe des roten Buttons, wird intern der Foto Ordner der Aufgabe zurückgesetzt. Hiernach bitte die Seite neu laden.

## Nützliche Funktionen

### Requests handling
```kotlin
get("/<route>"){}
post("/<route>"){}
delete("/<route>"){}
```
Für mehr Informationen siehe [Simple Routing](https://ktor.io/quickstart/guides/api.html#simple-routing)

### Parse JSON from Post Request
```kotlin
data class postData(val x: String, val z: Int) // Data Class die dem erwarteten Objekt entspricht
val requestData = call.receive<postData>() // Daten aus dem Post Body werden sofort als entsprechendes Objekt geparsed
```
Für mehr Informationen siehe [Receive Typed Objects](https://ktor.io/servers/calls/requests.html#post-put-and-patch)

### File 
```kotlin
val file1 = File("image.jpg")
// File umbenennen
val file2 = File("newImageName.jpg")
fil1.renameTo(file2)
```
Für mehr Information siehe [Kotlin File](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.io/java.io.-file/)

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
