# Launch Modes

Launch mode is an instruction for Android OS which specifies how the activity should be launched.

### Foreground & Back Stack Flow
<img width="700" height="350" alt="Gemini_Generated_Image_b9247f349f3ff2d7" src="https://github.com/user-attachments/assets/d318d10a-4773-4cc5-812a-07d5c3d40304" />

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

<img width="700" height="350" alt="2" src="https://github.com/user-attachments/assets/ccf54217-5564-43f9-bc16-4df81a45eec8" />

---

## 2. Single Top
If the instance of an activity already exists at the top of the stack, a new instance will not be created, and the Android system will route the intent information through **`onNewIntent()`**.

> **Note:** If the instance of an activity is not present at the top of the stack, then a new instance will be created.

**Example Stack Flow:**

<img width="700" height="350" alt="3" src="https://github.com/user-attachments/assets/6ab01eca-348f-4087-92fc-186d0f822a29" />


---

## 3. Single Task
Only one instance of an activity exists.

**Example Stack Flow:**

<img width="700" height="350" alt="4" src="https://github.com/user-attachments/assets/4bb38958-cc99-4212-a5b6-b616f8c4e6e2" />

And hence, **C** and **D** will be destroyed.

### Task Affinity
**Task affinity:** It means an activity will be launched in a separate task.

<img width="700" height="900" alt="5" src="https://github.com/user-attachments/assets/f4e63f5c-c6f2-4258-b461-49267f5450b8" />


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
<img width="700" height="350" alt="7" src="https://github.com/user-attachments/assets/9c9ff11a-d854-4930-8a96-47dc0380754f" />

---

## 4. Single Instance
Only a single instance is present in the entire task.

**Example Stack Flow:**

<img width="700" height="350" alt="6" src="https://github.com/user-attachments/assets/31f94bc3-481f-4369-8de1-acdf2b92b63c" />


Let's assume **D** is `singleInstance`. **D** is always the single and only member of a task.

```kotlin
val mIntent = Intent(...)
intent.setFlag(Intent...)
```
