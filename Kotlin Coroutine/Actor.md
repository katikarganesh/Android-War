# Actor

### What is an Actor?
Actors in Kotlin coroutines are a **design pattern built on top of channels**. They provide a way to encapsulate **state and behavior** inside a coroutine, ensuring that all interactions with that state happen **sequentially and safely** without explicit locks or synchronization.

- What is an Actor?An actor is a coroutine that has a mailbox (channel).
- Other coroutines communicate with it by sending messages into its channel.
- The actor processes messages one at a time, ensuring thread-safe state updates.
- This is inspired by the Actor Model in concurrency theory.


#### How to Create an Actor?
Kotlin provides the actor builder (an extension on CoroutineScope):
```kotlin
fun CoroutineScope.counterActor() = actor<Int> {
    var counter = 0
    for (msg in channel) {
        counter += msg
        println("Counter updated: $counter")
    }
}
```
```kotlin
fun main() = runBlocking {
    val counter = counterActor()

    // Send messages to actor
    counter.send(1)
    counter.send(2)
    counter.send(3)

    counter.close() // Close when done
}
```
The actor safely updates counter without race conditions.

##### Example: Bank Account
```kotlin
sealed class AccountMsg
data class Deposit(val amount: Int) : AccountMsg()
data class Withdraw(val amount: Int) : AccountMsg()
object GetBalance : AccountMsg()

fun CoroutineScope.accountActor() = actor<AccountMsg> {
    var balance = 0
    for (msg in channel) {
        when (msg) {
            is Deposit -> balance += msg.amount
            is Withdraw -> balance -= msg.amount
            GetBalance -> println("Balance: $balance")
        }
    }
}

fun main() = runBlocking {
    val account = accountActor()
    account.send(Deposit(100))
    account.send(Withdraw(40))
    account.send(GetBalance)
    account.close()
}
```
The actor ensure thread safe balance update state without lock.
