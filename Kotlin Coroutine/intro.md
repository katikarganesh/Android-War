# Kotlin Coroutines
Kotlin coroutines are lightweight concurrency tools that let you write asynchronous code in a sequential, easy-to-read style without blocking a thread.
### Core concept of coroutines
#### suspend function: 
suspend function is a function that can be paused and resumed without blocking the thread.
#### Coroutine Builder: 
launch, async, runBlocking, and withContext start the coroutine with different behaviour
#### Coroutine scope:
Define the lifecycle and context of the coroutine.
#### Structured Concurrency:
Parent coroutine manages child jobs, ensuring cancellation and error handling are consistent.
#### Dispatchers:
Control where the coroutine runs. (Dispatches.IO, Dispatchers.Main)

### Advanced Features:
#### Cancellation:
Cancellation in coroutines is cooperative; you request a coroutine to stop, but it only cancels when it reaches a suspension point like (delay, yield, or IO) that checks for cancellation.
Cancellation is managed through the job handle, and when cancelled, the coroutine throws a CancellationException.
#### Timeout:
withTimeout and withTimeoutOrNull cancel the coroutine after a specified duration.
#### Exception Handling:
Use CoroutineExceptionHandler for uncaught errors.
#### Flow:
Cold asynchronous stream.
#### Channel:
Communication between coroutines.

---
### Job Vs SupervisorJob:
A **Job** enforces strict structured concurrency where failure in any child cancels the parent and all siblings, while a **SupervisorJob** isolates failures so one child’s crash doesn’t affect others making it ideal for resilient scopes like viewModelScope in Android.

---
### Suspend Function:
A suspend function is a function that can be paused or resumed without blocking a thread.
They can only be called from another suspending function or coroutine.

##### Example
```kotlin
fun main() = runBlocking {
    println("Starting main function")
    val result = fetchData()
    println("Result: $result")
}

suspend fun fetchData(): String {
    delay(2.seconds) // Simulate a long-running operation
    return "Data fetched"
}
```
##### Output
```kotlin
Starting main function
Result: Data fetched
```
#### Best Practices:
- Don’t call suspend function directly from non-coroutines - wrap them in a launch or async
- Keep the suspend function small and focused.
- Combine with flow for continuous stream of data
- Use the right Dispatchers
  - Dispatchers.IO -> Network, Database
  - Dispatchers.Main -> UI

---
