Bei Aufgabe 4 soll ein _Get_ auf `/image/all` und ein _Delete_ auf `/image` implementiert werden.
Das Get soll dabei lediglich die Liste `images_taskOptional` als Json Array zurückgeben.
Das Delete soll ein Bild löschen. Dies gilt zum einen für das `ImageData` Objekt in der Liste `images_taskOptional`, als auch für die eigentliche Bilddatei. Das zu löschende Bild kann über die `imageId` identifiziert und den Query Parametern entnommen werden. Zum löschen der Bilddatei wird der `imagePath` benötigt.

Ähnliche wie bei Aufgabe 2 kann der Foto Ordner für Aufgabe 4 zurückgesetzt werden. Im Anschluss bitte die Seite neu laden.

## Ktor Cheatsheet

## Requests handling
```kotlin
get("/<route>"){}
post("/<route>"){}
delete("/<route>"){}
```
Für mehr Informationen siehe [Simple Routing](https://ktor.io/quickstart/guides/api.html#simple-routing)

### Query parameters
```kotlin
val queryParameters: Parameters = call.request.queryParameters
            
val params = queryParameters["someStringParam"] ?: "" 
val params = queryParameters["someIntParam"]?.toInt() ?: -1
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
call.respond(<data>) // data kann hier beispielsweise für ein JSON Objekt stehen
```
Für mehr Informationen siehe [Sending Response Content](https://ktor.io/servers/calls/responses.html#sending-response-content)

## Kotlin Cheatsheet
### Anlegen einer Variable
``` kotlin
val x = 3 // unveränderliche Variable
var z = 4 // veränderliche Variable
z = 5
```
Für mehr Information siehe [Kotlin Variablen](https://kotlinlang.org/docs/reference/basic-syntax.html)

### Listen
```kotlin
val listA = listOf<Int>(1,2,3) // unveränderliche List
val listB = mutableListOf<Int>(1,2,3) // veränderlicher Liste
listB.add(4)
```
Für mehr Information siehe [Kotlin Listen](https://kotlinlang.org/docs/reference/collections-overview.html)

### Data Class
```kotlin
data class exampleClass(val x: String, val z: Int)
val newExampleClass = exampleClass("Hello world", 1)
```
Für mehr Information siehe [Kotlin Data Class](https://kotlinlang.org/docs/reference/data-classes.html)

### For Loop & While
```kotlin
for(i in 0 until 5){}
for(image in images){}
while(x < 5){}
```
Für mehr Information siehe [Kotlin Loops](https://kotlinlang.org/docs/reference/control-flow.html)

### If statement
```kotlin
if(x < 5){
// Do something
} else {
// Do something
}
```
Für mehr Information siehe [Kotlin If](https://kotlinlang.org/docs/reference/control-flow.html#if-expression)

### File 
```kotlin
val file1 = File("image.jpg")

// File umbenennen
val file2 = File("newImageName.jpg")
file1.renameTo(file2)

// File löschen
file1.delete()
```
Für mehr Information siehe [Kotlin File](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.io/java.io.-file/)