# Kotlin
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

### For Loop
```kotlin
for(i in 0 until 5)
for(image in images)
```
Für mehr Information siehe [Kotlin Loops](https://kotlinlang.org/docs/reference/control-flow.html)

### File 
```kotlin
val file1 = File("image.jpg")
// File umbenennen
val file2 = File("newImageName.jpg")
fil1.renameTo(file2)
```
Für mehr Information siehe [Kotlin File](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.io/java.io.-file/)

# Ktor 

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

### Parse JSON from Post Request
```kotlin
data class postData(val x: String, val z: Int) // Data Class die dem erwarteten Objekt entspricht
val requestData = call.receive<postData>() // Daten aus dem Post Body werden sofort als entsprechendes Objekt geparsed
```
Für mehr Informationen siehe [Receive Typed Objects](https://ktor.io/servers/calls/requests.html#post-put-and-patch)

### Response
```kotlin
call.response(<data>) // data kann hier beispielsweise für ein JSON Objekt stehen
```
Für mehr Informationen siehe [Sending Response Content](https://ktor.io/servers/calls/responses.html#sending-response-content)

### Convert to JSON
```kotlin
val gson_pretty = GsonBuilder().setPrettyPrinting().create() // Bereits in der Application.kt implementiert!

// Konvertiertung von z.B. einer Liste in JSON
val exampleList = listOf<Int>(1,2,3)
val listAsJson = gson_pretty.toJson(exampleList)

```

# Kotlin HTML DSL
```kotlin
call.respondHtml {
  body {
    //Beispiel
    h1 { +"BeispielText"}
    p { +"BeispielText"}
    table {
         tr {
            td {}
         }
     }
  }
}
```
Für mehr Informationen siehe [Kotlin DSL for HTML](https://github.com/Kotlin/kotlinx.html/wiki/Getting-started)