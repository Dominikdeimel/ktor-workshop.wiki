Bei Aufgabe 2 soll ein _Post_ auf `/image` implementiert werden, wobei ein Bild umbenannt werden soll. Die benötigten Informationen müssen dem _Request Body_ entnommen werden und besitzen die folgende Struktur:
```javascript
{
imageId: 2,
newImageName: "newName"
}
```
Die ursprüngliche Dateiendung wird bereits im Frontend an den `newImageName` angefügt. Zum Parsen der Informationen muss zunächst eine _Data Class_ angelegt werden. Sobald alle Informationen bereitstehen, soll die entsprechende Bilddatei umbenannt werden. 
Hierbei muss auf den vollständigen Pfad `images/task2/<imageName>` geachtet werden. Die Liste `images_task2` muss ebenfalls angepasst werden. 
Das Frontend erwartet die komplette aktualisierte Liste von `ImageData` Objekten.

Mit Hilfe des roten Buttons wird der interne Ordner `images/task2` der Aufgabe zurückgesetzt. Dazu bitte nach Button Click die Seite neu laden.

## Ktor Cheatsheet

### Requests handling
```kotlin
get("/<route>"){}
post("/<route>"){}
delete("/<route>"){}
```
Für mehr Informationen siehe [Simple Routing](https://ktor.io/quickstart/guides/api.html#simple-routing)

### Parse JSON from Post Request
```kotlin
data class postData(val x: String, val z: Int) // Data Class die dem erwarteten Objekt entspricht (Muss Top Level sein!)
val requestData = call.receive<postData>() // Daten aus dem Post Body werden sofort als entsprechendes Objekt geparsed
```
Für mehr Informationen siehe [Receive Typed Objects](https://ktor.io/servers/calls/requests.html#post-put-and-patch)

### Response with Data
```kotlin
    val list = listOf<Int>(1,2,3)

    call.respond(list)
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

### File 
```kotlin
val file1 = File("someFolder/image.jpg")
val file2 = File("someFolder/newImageName.jpg")

// File umbenennen
file1.renameTo(file2)
// File löschen
file1.delete()
```
Für mehr Information siehe [Kotlin File](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.io/java.io.-file/)

### Kotlin Sugar
```kotlin
val list1 = listOf<Int>(1,2,3)
list1.forEach {
    println(it) // -> 1,2,3
}

val list2 = list1.filter { it < 3 } // list2 = [1,2]

val x = "Hello"
val z = "$x World"
```

Für mehr Informationen siehe [Kotlin List Operations](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/) und [Kotlin String Templates](https://kotlinlang.org/docs/reference/basic-types.html#string-templates)



