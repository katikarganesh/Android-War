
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

##### Example
```kotlin
data class User(val id: Int, val name: String)

fun main() {
    val user1 = User(1, "Alice")
    val user2 = User(1, "Alice")

    println(user1)              // toString → User(id=1, name=Alice)
    println(user1 == user2)     // equals → true checks structual equality
    println(user1 === user2)    // false checks referencial equality
    println(user1.hashCode())   // consistent hashCode
    println(user2.hashCode())   // consistent hashCode
    val user3 = user1.copy(name = "Bob") // copy with modification
    println(user3)              // User(id=1, name=Bob)

    // Destructuring
    val (id, name) = user1
    println("Id: $id, Name: $name")

    // Hashcode for this
    println(user3.hashCode())   // different hashcode
}
```

##### Output
> User(id=1, name=Alice)
> 
> true
> 
> false
>  
> 12345678
> 
> 12345678
>  
> User(id=1, name=Bob)
> 
> Id: 1, Name: Alice
> 
> 676767 
