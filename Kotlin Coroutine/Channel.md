# Kotlin Channel

A Channel in Kotlin is used for communication between coroutines.

Think of a channel as a pipeline or a queue where one coroutine can send data and another coroutine can receive that data.
- One coroutine sends data into the channel.
- Another coroutine receives data from the channel.
- Both coroutines can work independently.
- The channel manages the communication between them.

### Why do we need Channels?
Suppose we have two coroutines:
1. **Coroutine A** fetches user information from an API.
2. **Coroutine B** processes the user information.

We need a way for Coroutine A to send the result to Coroutine B.

Channels help us achieve this communication.

Without channels, we might use shared variables, callbacks, or other communication mechanisms. But channels provide a structured way to send and receive values between coroutines.

##### Important point:

Channels are useful when multiple coroutines need to communicate by sending and receiving values.

##### Example
```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.channels.Channel

fun main() = runBlocking {

    val channel = Channel<Int>()

    // Producer coroutine
    launch {
        channel.send(10)
        channel.send(20)
        channel.send(30)

        channel.close()
    }

    // Consumer coroutine
    launch {
        for (value in channel) {
            println("Received: $value")
        }
    }
}
```

#### Output:
```kotlin
Received: 10
Received: 20
Received: 30
```


### How does a Channel work internally?
A channel supports two main operations:
- send()	Sends data to the channel
- receive()	Receives data from the channel

Both operations are suspending functions.

That means they can pause the current coroutine without blocking the underlying thread.

##### Example
```kotlin
channel.send(100)

val result = channel.receive()
```
If the receiver is not ready, send() may suspend depending on the channel's capacity.

If no value is available, receive() suspends until a value arrives or the channel is closed.
##### Important point: 
A suspending function does not necessarily block a thread. It suspends the coroutine and allows the thread to do other work.

### Types of Channels in Kotlin

Kotlin provides different channel behaviors based on their capacity.

There are four commonly discussed types:
1. Rendezvous Channel
2. Buffered Channel
3. Unlimited Channel
4. Conflated Channel

---
#### Rendezvous Channel
This is the default channel when you don't specify a capacity.
```kotlin
val channel = Channel<Int>()
```

Its capacity is zero.

How does it work?

The sender and receiver must meet for the value to be transferred.
- If the sender sends a value and the receiver is not ready, the sender suspends.
- If the receiver waits and no value is available, the receiver suspends.
- Once both are ready, the value is transferred.

##### Example:
```kotlin
val channel = Channel<Int>(Channel.RENDEZVOUS)

launch {
    println("Sending data")
    channel.send(100)
    println("Data sent")
}

launch {
    delay(1000)
    val value = channel.receive()
    println("Received: $value")
}
```
The sender waits until the receiver receives the value.

**When to use:** When you want direct communication without storing pending values in a buffer.

---
#### Buffered Channel
A buffered channel can temporarily store values.
```kotlin
val channel = Channel<Int>(capacity = 3)
```

Here, the channel can hold three values without waiting for a receiver.

```kotlin
val channel = Channel<Int>(capacity = 3)

launch {
    channel.send(10)
    channel.send(20)
    channel.send(30)

    println("All values sent")
    channel.close()
}

launch {
    delay(1000)

    for (value in channel) {
        println(value)
    }
}
```

##### Output
```kotlin
All values sent
10
20
30
```
The producer can send all three values immediately because the buffer has space.

If the buffer becomes full, the next send() suspends until the consumer makes space.

**When to use:** When the producer and consumer work at different speeds and you want to temporarily store values.

---
#### Unlimited Channel
An unlimited channel can store as many values as its available memory allows.
```kotlin
val channel = Channel<Int>(Channel.UNLIMITED)
```

##### Example
```kotlin
val channel = Channel<Int>(Channel.UNLIMITED)

launch {
    repeat(100) {
        channel.send(it)
    }

    channel.close()
}

launch {
    for (value in channel) {
        println(value)
    }
}
```

The sender doesn't suspend because the channel buffer doesn't have a fixed capacity.

Important: Unlimited does not mean infinite memory. If too many values are stored, the application can run out of memory.

**When to use:** When you don't want the sender to wait for the receiver, and the amount of data is controlled.

---
#### Conflated Channel
A conflated channel keeps only the latest value when the consumer is slower than the producer.

```kotlin
val channel = Channel<Int>(Channel.CONFLATED)
```
##### Example
```kotlin
val channel = Channel<Int>(Channel.CONFLATED)

launch {
    channel.send(10)
    channel.send(20)
    channel.send(30)

    channel.close()
}

launch {
    delay(1000)

    for (value in channel) {
        println(value)
    }
}
```

The consumer will receive:

```kotlin
30
```
Why?
- Producer sends 10.
- Producer sends 20, replacing the pending 10.
- Producer sends 30, replacing the pending 20.
- Consumer receives the latest pending value: 30.
When to use: When only the latest value matters, such as the latest UI position or sensor reading.

---
#### Channel vs Flow table
| Feature | Channel | Flow |
| --- | --- | --- |
| Main purpose | Coroutine communication | Asynchronous data streams |
| Nature | Hot | Cold by default |
| API | `send()` / `receive()` | `emit()` / `collect()` |
| Multiple consumers | Yes, competing receivers | Each collector normally gets its own collection |
| Backpressure | Via suspending send and capacity | Via suspending emission and collection |
| Typical use | Producer-consumer communication | API/database data streams |

---
#### Difference between Channel and SharedFlow
SharedFlow is used to broadcast values to multiple collectors.

A Channel is generally used to transfer values between senders and receivers, where multiple receivers compete to receive values.
| Channel | SharedFlow |
| --- | --- |
| Communication mechanism | Broadcast stream |
| Multiple receivers compete for values | All active collectors can receive emissions |
| Has channel capacity | Has replay and buffer configuration |
| Can be closed | Cannot be closed directly |
| Supports `send()` and `receive()` | Supports `emit()` and `collect()` |

---
#### Important Notes:
**Are send() and receive() blocking functions?**
No. They are suspending functions. They suspend the coroutine when necessary without blocking the underlying thread.

**Can multiple coroutines send data to the same Channel?**
Yes. Multiple producer coroutines can send data to the same channel.

**Can multiple coroutines receive from the same Channel?**
Yes. Multiple consumers can receive from the same channel, but each value is received by only one consumer.

**What is the difference between close() and cancel()?**
- close() indicates that no more values will be sent. Already-buffered values can still be received.
- cancel() cancels the channel and discards buffered elements. Suspended operations are also affected.

**Can we use Channel for one-time events in Android?**
Yes. Channels can be used to communicate one-time events from a ViewModel to a consumer. However, lifecycle handling and delivery guarantees need careful consideration. SharedFlow is another common option.