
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


<br>
<br>
<br>

## How do data classes work with copy() in state management?
```kotlin
// Define immutable UI state
data class CounterState(
    val count: Int = 0,
    val isEnabled: Boolean = true
)

@Composable
fun CounterScreen() {
    var state by remember { mutableStateOf(CounterState()) }

    Column {
        Text("Count: ${state.count}")

        Button(
            onClick = { state = state.copy(count = state.count + 1) },
            enabled = state.isEnabled
        ) {
            Text("Increment")
        }

        Button(
            onClick = { state = state.copy(isEnabled = !state.isEnabled) }
        ) {
            Text(if (state.isEnabled) "Disable" else "Enable")
        }
    }
}
```
### Why This Works Well
1. <b>Immutability:</b> Each update creates a new CounterState object instead of mutating the old one.
2. <b>Copy method:</b> Only the changed property is updated, while others remain intact.
3. <b>Predictable recomposition:</b> Compose sees the new state object and re-renders correctly.
4. <b>Readability:</b> The intent of updates is clear and concise.

> Key Takeaway
>
> Data classes + copy() are the backbone of state-driven UI in Kotlin. They make your Compose code clean, immutable, and easy to debug.

