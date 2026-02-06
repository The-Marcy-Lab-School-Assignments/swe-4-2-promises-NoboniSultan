# Short Response Questions

## Question 1: Promise States

What are the three states of a Promise? For each state, explain what it represents and which Promise method (`.then()` or `.catch()`) is used to handle it.

**Your Answer:**
A Promise has three states: **pending**, **resolved**, and **rejected**. Pending means the asynchronous operation has not completed yet, resolved means the operation completed successfully and returns a value handled by `.then()`. Rejected means the operation failed or had an unexpected output, and that *error* is handled using `.catch()`.


## Question 2: Callback Hell vs. Promise Chaining

Explain why deeply nested callbacks (callback hell) are problematic, and describe how Promise chaining with `.then()` solves this problem.

**Your Answer:**
**Callback hell** is problematic because deeply nested callbacks make code hard to read, debug, and maintain. Promise chaining with `.then()` solves this by allowing asynchronous operations to be written in a linear, readable sequence. Each `.then()` returns a new Promise, which avoids deep nesting and makes the flow of asynchronous logic easier to follow.


## Question 3: Error Handling with `.catch()`

If you have a chain of three `.then()` calls followed by a single `.catch()`, and the second `.then()` throws an error, what happens? Why is this behavior useful?

**Your Answer:**
If the second `.then()` throws an error, the Promise chain immediately skips the remaining `.then()` calls and jumps to the `.catch()`. This happens because errors automatically propagate down the Promise chain until they are caught. This behavior is useful because it allows centralized error handling instead of checking for errors after every asynchronous step.

