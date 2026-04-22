# 🧵 Java Multithreading Example

## 📌 Description

This program demonstrates **basic multithreading in Java** using the `Thread` class.
It creates a **child thread** that runs concurrently with the **main thread**.

---

## ⚙️ How It Works

* A class `MyThread` extends the `Thread` class.
* The `run()` method is overridden to define the task of the child thread.
* Inside `main()`, a `MyThread` object is created and started using `start()`.
* The main thread simultaneously prints its own messages.

---

## 🔄 Output

The output may vary because both threads run **concurrently**.

Example:

```
Main Thread
Child Thread
Main Thread
Child Thread
...
```

👉 Order is **not fixed** due to thread scheduling.

---

## 🧠 Key Concepts

* `start()` → Creates a new thread and calls `run()`
* `run()` → Contains the code executed by the thread
* Multithreading → Multiple threads run **simultaneously**

---

## ⚠️ Important Notes

* `System.out.println()` is used by the main thread
* `System.err.println()` is used by the child thread
* Both may print in mixed order

---

## 🚀 Conclusion

This program shows how Java supports **parallel execution** using threads, improving performance and responsiveness.
