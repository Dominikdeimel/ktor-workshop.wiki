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
fil1.renameTo(file2)
```
Für mehr Information siehe [Kotlin File](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.io/java.io.-file/)

