
# Android Context

## 1. What is Context in Android?

### Definition (Interview Answer)

Context is an abstract class in Android that provides access to application-specific resources and services. It acts as a bridge between an Android application and the Android operating system.

In simple words:

Context tells Android **where you are in the application and gives you access to application-related information and operations.**

### Using Context, we can:

1. Access resources such as strings, colors, drawables, and layouts.
2. Start an Activity.
3. Start or stop a Service.
4. Display Toast messages.
5. Access SharedPreferences.
6. Access databases.
7. Access system services like LocationManager and NotificationManager.
8. Access application information and package details.

### Real-life example

Think of an Android application as an office.

- Application = Office
- Activity = A particular department
- Context = Your access card
- Android OS = Building management

Your access card gives you permission to access different resources and services inside the building.

Similarly, Android Context gives your application components access to Android resources and system services.

---

## 2. Context Class Hierarchy

Context is an abstract class.

The important class hierarchy is:

```text
                 Context (Abstract Class)
                         |
                  ContextWrapper
                         |
              ContextThemeWrapper
                         |
                      Activity

ContextWrapper
       |
   Service

Application
       |
ContextWrapper
```

### Important classes

| Class | Description |
|---|---|
| Context | Abstract base class |
| ContextWrapper | Delegates calls to another Context |
| ContextThemeWrapper | Adds theme support |
| Activity | Context associated with a screen |
| Service | Context associated with a background service |
| Application | Context associated with the entire application process |

**Note:** Activity and Service are Context subclasses through ContextWrapper. Application is also a ContextWrapper subclass.

---

## 3. Types of Context in Android

There are mainly two Context types you should understand for interviews.

### A. Activity Context

Activity Context belongs to a particular Activity.

It is generally used when you need something related to the current screen, such as:

- Inflating views with the Activity theme.
- Showing dialogs.
- Starting another Activity.
- Working with UI-related components.

#### Example

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        Toast.makeText(
            this,
            "Welcome to Android",
            Toast.LENGTH_SHORT
        ).show()
    }
}
```

Here, `this` represents the current MainActivity Context.

You can also write:

```kotlin
this@MainActivity
```

**Important:** Activity Context is tied to the Activity lifecycle. When the Activity is destroyed, you should avoid keeping references to it unnecessarily.

### B. Application Context

Application Context belongs to the entire application.

It is available throughout the application's process lifecycle.

You can access it using:

```kotlin
applicationContext
```

#### Example

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val sharedPreferences =
            applicationContext.getSharedPreferences(
                "MyPreferences",
                Context.MODE_PRIVATE
            )

        val editor = sharedPreferences.edit()
        editor.putString("username", "John")
        editor.apply()
    }
}
```

Here, we are using Application Context to access SharedPreferences.

Application Context is useful for:

- Database initialization.
- SharedPreferences.
- Repository or singleton initialization.
- Application-wide operations.
- Long-lived objects that should not hold an Activity reference.

---

## 4. Difference Between Activity Context and Application Context

This is one of the most frequently asked Android interview questions.

| Feature | Activity Context | Application Context |
|---|---|---|
| Scope | Particular Activity | Entire application process |
| Lifecycle | Activity lifecycle | Application process lifecycle |
| Theme | Activity-specific theme | Application-level configuration/theme |
| Dialog | Can show Activity dialogs | Cannot directly show Activity-bound dialogs |
| UI operations | Suitable | Generally not suitable |
| Memory leak risk | Higher if retained | Lower for long-lived objects |
| Example | `this` | `applicationContext` |

### Practical Example: When to Use Which Context?

#### Scenario 1: Displaying an AlertDialog

Use Activity Context:

```kotlin
AlertDialog.Builder(this)
    .setTitle("Confirmation")
    .setMessage("Are you sure?")
    .setPositiveButton("Yes", null)
    .show()
```

**Why?**

Because the dialog needs an Activity window and its theme.

#### Scenario 2: Initializing a Database

Application Context is generally preferred:

```kotlin
val database = Room.databaseBuilder(
    applicationContext,
    AppDatabase::class.java,
    "my_database"
).build()
```

**Why?**

Because the database can live longer than a particular Activity. Holding an Activity reference unnecessarily could cause a memory leak.

#### Scenario 3: Starting an Activity

From an Activity:

```kotlin
val intent = Intent(this, SecondActivity::class.java)
startActivity(intent)
```

From Application Context:

```kotlin
val intent = Intent(
    applicationContext,
    SecondActivity::class.java
)

intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)

applicationContext.startActivity(intent)
```

**Important interview point:** When starting an Activity from a non-Activity Context, you generally need `FLAG_ACTIVITY_NEW_TASK`.

---

## 5. What is ContextWrapper?

ContextWrapper is a class that wraps another Context and delegates its operations to that Context.

In simple words, it acts as a wrapper around an existing Context.

### Example

```kotlin
class MyContextWrapper(base: Context) :
    ContextWrapper(base) {

    fun getAppName(): String {
        return getString(R.string.app_name)
    }
}
```

Here:

- `base` is the original Context.
- ContextWrapper delegates Context operations to the base Context.
- We can extend its functionality.

**Interview Answer:** ContextWrapper allows us to modify or extend Context behavior without directly modifying the original Context implementation.

---

## 6. What is ContextThemeWrapper?

ContextThemeWrapper is a subclass of ContextWrapper that allows a Context to have a specific theme.

It is useful when you want to inflate views or create UI components with a particular theme.

### Example

```kotlin
val themedContext = ContextThemeWrapper(
    this,
    R.style.MyCustomTheme
)

val dialog = AlertDialog.Builder(themedContext)
    .setTitle("Hello")
    .setMessage("Custom themed dialog")
    .create()

dialog.show()
```

**Interview Answer:** ContextThemeWrapper provides theme-specific functionality over an existing Context.

---

## 7. How Do You Get Context in Different Android Components?

This is another important interview question.

| Component | How to Access Context |
|---|---|
| Activity | `this` |
| Fragment | `requireContext()` |
| Service | `this` |
| Application | `this` |
| Adapter | Pass Context through constructor |
| BroadcastReceiver | `onReceive(context, intent)` |
| View | `context` |

### Example 1: Context in Fragment

```kotlin
class HomeFragment : Fragment() {

    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?
    ) {
        super.onViewCreated(view, savedInstanceState)

        Toast.makeText(
            requireContext(),
            "Welcome",
            Toast.LENGTH_SHORT
        ).show()
    }
}
```

Difference:

- `context` can be null.
- `requireContext()` returns a non-null Context or throws an exception if the Fragment is not attached.

### Example 2: Context in RecyclerView Adapter

```kotlin
class UserAdapter(
    private val context: Context,
    private val users: List<String>
) : RecyclerView.Adapter<UserAdapter.UserViewHolder>() {

    override fun onCreateViewHolder(
        parent: ViewGroup,
        viewType: Int
    ): UserViewHolder {

        val view = LayoutInflater.from(context)
            .inflate(
                android.R.layout.simple_list_item_1,
                parent,
                false
            )

        return UserViewHolder(view)
    }

    override fun getItemCount(): Int = users.size

    override fun onBindViewHolder(
        holder: UserViewHolder,
        position: Int
    ) {
        holder.itemView.findViewById<TextView>(
            android.R.id.text1
        ).text = users[position]
    }

    class UserViewHolder(itemView: View) :
        RecyclerView.ViewHolder(itemView)
}
```

Here, we pass Context from Activity or Fragment when creating the adapter.

**Important:** If an adapter needs to display UI elements, prefer passing the Activity Context when appropriate. Avoid storing an Activity Context in long-lived objects unnecessarily.

---

## 8. What is Context Memory Leak?

This is a very important question for experienced Android developers.

A memory leak happens when an object retains a reference to another object even though that object should no longer be needed.

### Example of Memory Leak

```kotlin
object MySingleton {

    var context: Context? = null
}
```

Inside Activity:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        MySingleton.context = this
    }
}
```

### What is the problem?

Here, `this` refers to MainActivity.

The singleton can live longer than the Activity. Even after the Activity is destroyed, the singleton continues holding its reference.

Therefore, the Activity may not be garbage collected, resulting in a memory leak.

### Correct Approach

```kotlin
object MySingleton {

    private var context: Context? = null

    fun initialize(context: Context) {
        this.context = context.applicationContext
    }
}
```

Now, we store Application Context instead of Activity Context.

**Interview Point:** Never unnecessarily store an Activity Context in a singleton, static variable, or long-lived object.

Note: Application Context can prevent this particular Activity leak, but it does not automatically make every singleton or lifecycle design safe.

---

## 9. Important Methods Available in Context

Some commonly used methods:

| Method | Purpose |
|---|---|
| `getString()` | Access string resources |
| `getResources()` | Access application resources |
| `getDrawable()` | Access drawable resources |
| `getSystemService()` | Access Android system services |
| `startActivity()` | Start an Activity |
| `startService()` | Start a Service |
| `stopService()` | Stop a Service |
| `getSharedPreferences()` | Access SharedPreferences |
| `getApplicationContext()` | Get Application Context |
| `getPackageName()` | Get application package name |
| `getCacheDir()` | Get application cache directory |
| `getFilesDir()` | Get internal files directory |

### Example: Accessing a System Service

```kotlin
val notificationManager =
    getSystemService(
        Context.NOTIFICATION_SERVICE
    ) as NotificationManager
```

Here, Context provides access to Android's NotificationManager system service.

---

## 10. Real-Time Interview Scenario

**Question: Suppose you have an Activity, and you pass its Context to a singleton class. The user rotates the device. What happens?**

### Answer:

When the device rotates, the Activity is normally destroyed and recreated.

However, the singleton may still hold a reference to the old Activity.

As a result:

1. Old Activity cannot be garbage collected.
2. Old Activity's views and associated objects may remain in memory.
3. A memory leak can occur.

**Solution:** Use Application Context for application-wide operations, or avoid retaining Context altogether. Use lifecycle-aware components when Activity-specific operations are required.

---

# 11. Top 10 Android Context Interview Questions and Answers

### Q1. Is Context an interface or an abstract class?

**Answer:** Context is an abstract class in Android.

### Q2. Can we use Application Context to show a Toast?

**Answer:** Yes.

```kotlin
Toast.makeText(
    applicationContext,
    "Hello",
    Toast.LENGTH_SHORT
).show()
```

### Q3. Can we show an AlertDialog using Application Context?

**Answer:** Not directly in the normal way. AlertDialog needs a suitable Activity window Context.

### Q4. What is the difference between `this` and `applicationContext`?

**Answer:**

- `this` inside an Activity refers to Activity Context.
- `applicationContext` refers to the Application Context.

### Q5. Why do we need Context in Android?

**Answer:** Context provides access to resources, system services, application information, and Android component operations.

### Q6. Can we start an Activity using Application Context?

**Answer:** Yes, but we generally need to add `FLAG_ACTIVITY_NEW_TASK`.

### Q7. Which Context should we use inside a Singleton class?

**Answer:** Prefer Application Context if the singleton genuinely needs Context. Avoid storing Activity Context because it can cause memory leaks.

### Q8. What is the difference between ContextWrapper and ContextThemeWrapper?

**Answer:**

- ContextWrapper wraps another Context and delegates its operations.
- ContextThemeWrapper additionally provides theme-specific functionality.

### Q9. Does Application Context have access to Activity UI?

**Answer:** Application Context can access application resources and services, but it does not have an Activity window. Therefore, it cannot directly perform Activity-window-based UI operations like displaying a normal AlertDialog.

### Q10. What happens to Application Context when an Activity is destroyed?

**Answer:** Application Context remains available as long as the application process remains alive. Destroying an Activity does not destroy the Application Context.

---

# 12. Quick Revision – Android Context Cheat Sheet

| Concept | Key Point |
|---|---|
| Context | Abstract class |
| Activity Context | Specific Activity lifecycle |
| Application Context | Application process scope |
| ContextWrapper | Wraps another Context |
| ContextThemeWrapper | Adds theme support |
| Activity Context | Suitable for dialogs and themed UI |
| Application Context | Suitable for long-lived objects |
| Memory Leak | Avoid retaining Activity Context in Singleton |
| Fragment Context | `requireContext()` |
| View Context | `context` |
| Service Context | `this` |

### Important Things to Remember

1. Never unnecessarily hold Activity Context inside a Singleton.
2. Use Activity Context for Activity-specific UI operations.
3. Use Application Context for long-lived application-wide operations.
4. Use `FLAG_ACTIVITY_NEW_TASK` when starting an Activity from Application Context.
5. Context is an abstract class, not an interface.
6. Application Context lives as long as the application process, not necessarily forever.

---

# 13. Best Interview Answer – What is Android Context?

If an interviewer asks, "What is Context in Android?", you can give this answer:

"Context is an abstract class in Android that provides access to application-specific resources and system services. It acts as a bridge between our application and the Android operating system.

We mainly work with Activity Context and Application Context.

Activity Context is associated with a particular Activity lifecycle and is useful for UI-related operations such as displaying dialogs and inflating themed layouts.

Application Context is associated with the application process lifecycle and is useful for long-lived operations such as database initialization and SharedPreferences.

We should be careful while using Activity Context in Singleton classes because retaining an Activity reference can cause memory leaks."

---

## Final Interview Preparation Recommendation

Don't just memorize the definition. Make sure you understand these four topics deeply:

1. Activity Context vs Application Context.
2. Context class hierarchy.
3. Context memory leaks.
4. Context usage in Activity, Fragment, Service and Adapter.

These four topics cover a significant portion of practical Context-related Android interview discussions.
