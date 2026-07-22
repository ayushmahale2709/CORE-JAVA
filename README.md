# ☕ Java Backend Course Roadmap

---

# 🔹 DAY 1: Java Setup & Basics (0:00 - 1:50:20)

## Course Introduction
- 0:00 - Course Introduction
- 6:06 - Message from Faisal

## Java Basics
- 12:46 - Introduction to Java
- 19:52 - Install Java on Windows
- 31:23 - Install Java on Mac
- 34:39 - Install Java on Linux

## Java Runtime
- 39:06 - JDK vs JVM vs JRE
- 52:18 - Behind the Scenes of Java Code Execution
- Java Architecture
  - Compiler
  - Class Loader
  - Bytecode
  - JVM Memory
- JVM Memory Areas
  - Heap
  - Stack
  - Metaspace
  - Program Counter (PC) Register
  - Native Method Stack
- Garbage Collection Basics

## IntelliJ IDEA
- 58:53 - Installing IntelliJ IDEA
- 1:10:01 - First Java Program
- 1:18:51 - Enhancing IntelliJ Experience
- 1:22:27 - Main Method in Java 25
- Command Line Compilation
  - javac
  - java

## Java Fundamentals
- 1:31:57 - Variables
- 1:42:21 - Constants
- 1:46:24 - Comments
- 1:50:20 - Variable Naming Rules

---

# 🔹 DAY 2: Data Types & Control Flow (2:02:12 - 3:11:06)

## Data Types
- 2:02:12 - Data Types Hands-On
- Primitive Data Types
- Reference Data Types
- Type Casting
  - Implicit
  - Explicit
- Wrapper Classes
- Autoboxing & Unboxing

## Strings
- String
- StringBuilder
- StringBuffer
- String Pool

## Control Flow
- 2:26:05 - if
- else
- switch
- Loops

## Arrays
- 1D Arrays
- 2D Arrays
- Enhanced For Loop
- Varargs

## Methods
- 3:03:34 - Methods
- Method Overloading
- Pass by Value
- Recursion Basics

## Operators
- 3:11:06 - Operators in Java

---

# 🔹 DAY 3: Object-Oriented Programming (3:38:08 - 6:26:05)

## OOP Basics
- 3:38:08 - What is OOP?
- 3:43:18 - Classes & Objects

## Object Class
- toString()
- equals()
- hashCode()

## Java Keywords
- this
- super
- static
- final

## Constructors
- 4:03:58 - Built-in Classes & Objects
- 4:13:34 - Constructors
- Getters
- Setters
- Constructor Chaining

## Modern Java
- 4:38:39 - Records

## OOP Principles
- 4:44:05 - Encapsulation
- 4:54:26 - Inheritance
- Composition vs Inheritance
- 5:25:44 - Polymorphism
- Method Overriding
- Dynamic Method Dispatch (Runtime Polymorphism)
- 5:43:23 - Abstract Classes
- 6:06:25 - Interfaces
  - Default Methods
  - Static Methods

## Why OOP?
- 6:26:05 - Why Learn OOP Before Spring Boot

---

# 🔹 DAY 4: Collections Framework (6:29:47 - 7:15:29)

## Collections
- 6:29:47 - Introduction to Collections
- List

### List Implementations
- ArrayList
- LinkedList

### Set Implementations
- 6:52:14 - Set
- HashSet
- LinkedHashSet
- TreeSet

### Map Implementations
- 6:56:50 - Map
- HashMap
- LinkedHashMap
- TreeMap

### HashMap Internals
- Internal Working
- equals()
- hashCode()

## Generics
- 7:02:17 - Generics
- Generic Wildcards
  - ? extends
  - ? super

## Traversing Collections
- 7:07:03 - Different Ways

## Sorting
- Comparable
- Comparator

---

# 🔹 DAY 5: Exception Handling (7:15:29 - 8:21:14)

## Exception Basics
- 7:15:29 - Exceptions
- Exception Handling
- Errors

## try-catch
- 7:22:56 - try...catch
- Multiple catch
- finally

## Exception Hierarchy
- 7:36:59 - Exception Hierarchy
- Checked Exceptions
- Unchecked Exceptions

## Throwing Exceptions
- throw
- throws

## Custom Exceptions
- 8:08:51 - Custom Exception
- 8:16:23 - Multiple Custom Exceptions

## Resource Management
- Try-with-Resources
- AutoCloseable

---

# 🔹 DAY 6: Functional Programming (8:21:14 - 9:27:44)

## Functional Programming Basics
- Functional Interfaces
- Lambda Expressions
- Method References

## Built-in Functional Interfaces
- Function
- BiFunction
- Consumer
- BiConsumer
- Predicate
- BiPredicate
- Supplier

## Practice
- Real Examples
- Built-in Functional Interfaces Summary

---

# 🔹 DAY 7: Streams & Optional (9:27:44 - 11:54:31)

## Streams
- Introduction
- Stream Pipeline
- Creating Streams
- Different Stream Sources

## Intermediate Operations
- filter()
- map()
- sorted()
- flatMap()
- distinct()
- peek()

## Stream Challenges
- BookStore Inventory Management

## Terminal Operations
- reduce()
- collect()
- findFirst()
- findAny()
- groupingBy()
- partitioningBy()
- Collectors Utility Methods

## Error Handling
- Error Handling in Streams
- NullPointerException

## Optional
- Introduction
- Safe Value Retrieval
- Functional Operations
- Best Practices

---

# 🔹 DAY 8: Multithreading

## Basics
- Process vs Thread
- Creating Threads
- Runnable vs Thread
- Thread Lifecycle

## Thread Safety
- Synchronization
- synchronized Keyword
- Race Condition
- Deadlock
- volatile Keyword

## Concurrency Utilities
- Executor Framework
- Callable
- Future
- Thread Pool
- Concurrent Collections

---

# 🔹 DAY 9: File Handling & I/O

## File Handling
- File Class

## Streams
- Byte Streams
- Character Streams

## Buffered I/O
- BufferedReader
- BufferedWriter

## Serialization
- Serialization
- Deserialization

## NIO
- Java NIO Basics

## File Operations
- Reading Files
- Writing Files

---

# 🔹 DAY 10: JDBC

## JDBC Basics
- What is JDBC?
- JDBC Architecture
- JDBC Driver

## Database Connectivity
- Connection
- Statement
- PreparedStatement
- ResultSet

## Database Operations
- CRUD Operations
- Transactions
  - Commit
  - Rollback
- Batch Processing


---

# Additional Interview Topics

## Enums
- Creating Enums
- Enum Methods
- Enum Constructors

## Annotations
- @Override
- @Deprecated
- @SuppressWarnings
- @FunctionalInterface

## Date & Time API
- LocalDate
- LocalTime
- LocalDateTime
- DateTimeFormatter

## Reflection (Basics)
- Class
- Method
- Field
- Constructor

---

# Collections Deep Dive

## HashMap Internals
- Hashing
- Buckets
- hashCode()
- equals()
- Collision
- Load Factor
- Rehashing
- Treeification

## Comparable vs Comparator

---

# Multithreading Extras

## Atomic Classes
- AtomicInteger

## Locking
- ReentrantLock

## CompletableFuture (Basics)

---

# JDBC Extras

## SQL Injection

## PreparedStatement vs Statement

## Connection Pooling (Introduction)

## Performance
- Connection Pooling (Introduction)
