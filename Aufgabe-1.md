Bei Aufgabe 1 soll ein _Get_ auf `/image` implementiert werden, wobei Bilder anhand eines gegebenen Strings gefiltert werden sollen. Der String soll den _Query Parametern_ entnommen werden. Der entsprechende Parameter heißt `search_param`.
Innerhalb des Frontends kann unter Aufgabe 1 eine Zeichenkette eingeben werden. Als Response wird ein JSON Array, mit `ImageData` Objekten erwartet. Für jedes passende Bild wird ein entsprechendes `ImageData` Objekt benötigt.
Um zu überprüfen, ob ein String in einer Zeichenkette vorhanden ist, kann die Methode `contains` genutzt werden.

Ein `ImageData` Objekt besitzt dabei folgenden Aufbau:
```javascript
{
imageId: 1,
imageName: "Desert.jpg",
imagePath: "image/task1/Desert.jpg"
}
```
Dabei sollen alle Bilder zurückgegeben, bei denen der `imageName` den String `search_param` enthält.

Als Hilfestellung hier der logische Aufbau der Aufgabe:
```kotlin
    routing {
        get("/"){
            // Query Parameter 
            // Logic 
            // Response 
        }  
    }
```
## Ktor Cheatsheet

### Requests handling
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
val gson_pretty = GsonBuilder().setPrettyPrinting().create() // Not relevant for Hands-On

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

} else {

}
```
Für mehr Information siehe [Kotlin If](https://kotlinlang.org/docs/reference/control-flow.html#if-expression)
