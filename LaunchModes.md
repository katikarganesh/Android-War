# Launch Modes

Launch mode is an instruction for Android OS which specifies how the activity should be launched.

### Foreground & Back Stack Flow
* **Initial:** Foreground: `A` | Back Stack: *(empty)*
* **Start B:** Foreground: `B` | Back Stack: `A`
* **Start C:** Foreground: `C` | Back Stack: `B`, `A`
* **Navigate Back:** Foreground: `B` | Back Stack: `A`

* **Task:** It is a collection of activities that a user interacts with when performing a certain task.
* **Back Stack:** Activities are arranged in the order in which each activity is opened. This maintained stack is called the back stack.

### 4 Types of Launch Modes
* Standard (Default)
* Single Top
* Single Task
* Single Instance

---

## 1. Standard (Default)
This is the default mode of an activity if not specified. In other words, you can create the same activity multiple times in the same task as well as in a different task.

**Example Stack Flow:**
* `[A]`
* Start `B` → `[A, B]`
* Start `C` → `[A, B, C]`
* Start `D` → `[A, B, C, D]`
* Start `D` → `[A, B, C, D, D]`

---

## 2. Single Top
If the instance of an activity already exists at the top of the stack, a new instance will not be created, and the Android system will route the intent information through **`onNewIntent()`**.

> **Note:** If the instance of an activity is not present at the top of the stack, then a new instance will be created.

**Example Stack Flow:**
* `[A]`
* Start `B` → `[A, B]`
* Start `C` → `[A, B, C]`
* Start `D` → `[A, B, C, D]`
* Start `D` → `[A, B, C, D]` *(existing top instance `D` is reused)*

---

## 3. Single Task
Only one instance of an activity exists.

**Example Stack Flow:**
* `[A]`
* Start `B` → `[A, B]`
* Start `C` → `[A, B, C]`
* Start `D` → `[A, B, C, D]`
* Start `B` → `[A, B]`

And hence, **C** and **D** will be destroyed.

### Task Affinity
**Task affinity:** It means an activity will be launched in a separate task.

#### Single Task without Task Affinity
* **Task 1:** `[A]`
* Start `B` → **Task 1:** `[A, B]`
* Start `C` → **Task 1:** `[A, B, C]`
* Start `D` → **Task 1:** `[A, B, C, D]`
* Start `B` → **Task 1:** `[A, B]` *(C and D are destroyed)*

#### Single Task with Task Affinity
* **Task 1:** `[A]`
* Start `B` → **Task 2:** `[B]`
* Start `C` → **Task 2:** `[B, C]`
* Start `B` → **Task 2:** `[B]` *(C is destroyed)*

* By default, all activities share the same affinity (package name).
* Task affinity is the affinity of the activity that created it (also called the root activity).

#### Example
```xml
<application ...>
    <activity android:name="ActivityA" />

    <activity
        android:name="ActivityB"
        android:taskAffinity="com.something" />
</application>
```
* **Activity A:** `com.myapp`
* **Activity B:** `com.something`

---

## 4. Single Instance
Only a single instance is present in the entire task.

**Example Stack Flow:**
* **Task 1:** `[A, B, C]`
* Start `D` (where `D` is `singleInstance`) → **Task 2:** `[D]`

Let's assume **D** is `singleInstance`. **D** is always the single and only member of a task.

```kotlin
val mIntent = Intent(...)
intent.setFlag(Intent...)
```
