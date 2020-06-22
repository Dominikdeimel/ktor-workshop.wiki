Bei Aufgabe 3 soll ein _Get_ auf `/raw` implementiert werden. Hierbei muss mit Hilfe des Kotlin _HTML Builders_ ein HTML Objekt zurückgegeben werden. 
Für den Inhalt kann beispielsweise eine Überschrift, ein beliebiger Text oder auch Bilder angezeigt werden. 

Eine mögliche Umsetzung ist hier zu sehen:

![](https://github.com/Dominikdeimel/ktor-workshop/blob/master/assets/task3.png)

Zur Aktualisierung des Frontends kann mithilfe des roten Buttons ein erneuter Request abgesetzt werden.

## Ktor Cheatsheet
### Requests handling
```kotlin
get("/<route>"){}
post("/<route>"){}
delete("/<route>"){}
```
Für mehr Informationen siehe [Simple Routing](https://ktor.io/quickstart/guides/api.html#simple-routing)

### Kotlin HTML DSL
```kotlin
    call.respondHtml {
      body {
        //Beispiel
        for(i in 0 until 5){
            h1 { +"BeispielText"}
        }
        p { +"BeispielText"}
        img(src = "") { }
        }
      }
```
Für mehr Informationen siehe [Kotlin DSL for HTML](https://github.com/Kotlin/kotlinx.html/wiki/Getting-started)

## Kotlin Cheatsheet

### For Loop & While
```kotlin
for(i in 0 until 5){}
for(image in images){}
while(x < 5){}
```
Für mehr Information siehe [Kotlin Loops](https://kotlinlang.org/docs/reference/control-flow.html)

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
