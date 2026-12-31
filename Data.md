
# Data Class
In Kotlin, data classes are special classes designed to hold data. They automatically provide useful methods like `toString()`, `equals()`, `hashCode()`, and `copy()` without requiring you to write boilerplate code.

### Why Use Data Classes
><b>Automatic methods:</b> You get `toString`, `equals`, `hashCode`, and `copy` for free.
>
><b>Immutability:</b> Typically used with val properties, making objects safer and predictable.
>
><b>Destructuring:</b> You can unpack properties directly into variables.
>
><b>Serialization:</b> Commonly used with JSON libraries like Gson or Moshi.

### Rules for Data Classes
>Must have at least one property in the primary constructor.
>
>Properties in the primary constructor marked with val or var are used for generated methods.
>
>Cannot be abstract, open, sealed, or inner.


```kotlin
fun main() {
    val name = "Kotlin"
    println("Hello, \$name!")
}
```
