# LESSON 02: JDK, JRE, JVM & INTERNAL JVM ARCHITECTURE

**Subject:** Java Programming
**Level:** Beginner to Advanced
**Learning Goal:** Understand how JVM works internally, how Java classes are loaded, verified, initialized and executed, and how JVM manages memory.

---

# 1. Introduction to JVM Architecture

In Lesson 01, we learned how Java source code is converted into bytecode and executed.

Now let's understand what happens internally when we execute a Java program.

Consider this command:

```bash
java Demo
```

What happens internally?

1. Java launcher starts the Java runtime.
2. JVM is initialized.
3. The requested starting class is loaded.
4. The traditional main method is identified.
5. The class is verified, prepared and initialized as needed.
6. The main method starts executing.
7. JVM executes bytecode using its execution mechanisms.

The JVM is responsible for executing Java bytecode and providing the runtime environment.

---

# 2. Difference Between JDK, JRE and JVM

These three terms are closely related, but their responsibilities are different.

## A. JVM – Java Virtual Machine

JVM stands for Java Virtual Machine.

It is an abstract machine that provides the environment required to execute Java bytecode.

### Main responsibilities

1. Loading classes.
2. Verifying bytecode.
3. Managing runtime memory.
4. Executing bytecode.
5. Supporting garbage collection.
6. Managing threads and runtime operations.

Example:

```java
class Demo {

    public static void main(String[] args) {

        System.out.println("Hello Java");

    }

}
```

After compilation:

```bash
javac Demo.java
```

The generated `Demo.class` file contains bytecode.

JVM executes this bytecode.

**Important:** Different operating systems have compatible JVM implementations. This allows the same Java bytecode to run on different platforms.

## B. JRE – Java Runtime Environment

JRE stands for Java Runtime Environment.

It provides the runtime components required to run Java applications.

Conceptually, it includes:

- JVM.
- Java class libraries.
- Supporting runtime components.

Example:

Suppose a developer has already compiled a Java application.

Another person only wants to run that application.

They need a suitable Java runtime environment.

## C. JDK – Java Development Kit

JDK stands for Java Development Kit.

It provides the tools required to develop, compile, debug and run Java applications.

Important tools include:

| Tool    | Purpose                       |
| ------- | ----------------------------- |
| javac   | Java compiler                 |
| java    | Java application launcher     |
| javadoc | Documentation generator       |
| jar     | Creates and manages JAR files |
| jdb     | Java debugger                 |
| jshell  | Interactive Java shell        |

### Relationship

```text
             JDK
              |
       Development Tools
              |
              v
             JRE
              |
      Runtime Components
              |
              v
             JVM
              |
       Executes Bytecode
```

**Remember:**

- JVM → Executes bytecode.
- JRE → Provides runtime environment.
- JDK → Provides development tools and runtime components.

### Important Technical Note

Before Java 9, separate JRE distributions were commonly available.

From Java 9 onwards, Java became modular through the Java Platform Module System.

Modern JDK distributions do not necessarily provide a separate JRE installation.

Therefore, JRE is still a useful conceptual term, even when a separate JRE installer is not available.

---

# 3. What Is JVM Architecture?

JVM architecture describes the internal components responsible for loading, verifying, storing and executing Java bytecode.

The major components are:

1. Class Loader Subsystem.
2. Runtime Data Areas.
3. Execution Engine.
4. Java Native Interface (JNI).
5. Native Method Libraries.

### JVM Architecture Diagram

```text
             JAVA SOURCE CODE
                    |
                    v
              JAVA COMPILER
                 (javac)
                    |
                    v
              BYTECODE FILE
                (.class)
                    |
                    v
          +---------------------+
          |         JVM         |
          |                     |
          |  CLASS LOADER       |
          |  SUBSYSTEM          |
          |                     |
          |  RUNTIME DATA AREAS |
          |                     |
          |  EXECUTION ENGINE   |
          |                     |
          |  JNI                |
          +---------------------+
                    |
                    v
             NATIVE LIBRARIES
                    |
                    v
             MACHINE EXECUTION
```

---

# 4. Class Loader Subsystem

The Class Loader is responsible for loading Java class definitions into JVM memory.

When we execute:

```bash
java Demo
```

The Java launcher requests the JVM to start with the `Demo` class.

The Class Loader subsystem loads the required classes.

**Important:** JVM does not automatically search every Java file in a project and choose the first file containing main.

The class specified to the Java launcher is the starting class.

Example:

```text
Project/
    Demo.java
    Student.java
    Calculator.java
```

If we execute:

```bash
java Calculator
```

The `Calculator` class is requested as the starting class.

If we execute:

```bash
java Demo
```

The `Demo` class is requested as the starting class.

## Three Main Types of Class Loaders

### A. Bootstrap Class Loader

It loads fundamental Java platform classes.

Examples:

- java.lang.String
- java.lang.Object
- java.lang.System

It is implemented as part of the JVM and is commonly represented by a null class-loader reference in Java APIs.

### B. Platform Class Loader

It loads platform classes and modules that belong to the Java platform.

It replaced the earlier Extension Class Loader role in modern Java.

### C. Application Class Loader

It loads application classes from the application classpath and related configured locations.

Example:

```java
class Student {

    public static void main(String[] args) {

        System.out.println("Student class loaded");

    }

}
```

The Student class can be loaded by the Application Class Loader.

---

# 5. Three Important Stages of Class Loading

Class loading and class initialization involve three major phases:

1. Loading.
2. Linking.
3. Initialization.

## A. Loading

During loading:

- JVM locates the binary representation of a class.
- Reads its class-file data.
- Creates the corresponding runtime class representation.
- Creates a Class object representing that loaded class.

Example:

```java
class Student {
}
```

When this class is required, the Class Loader loads its definition.

## B. Linking

Linking prepares a loaded class for execution.

It contains three stages.

### 1. Verification

The Bytecode Verifier checks whether the class-file bytecode satisfies JVM verification rules.

It checks things such as:

- Valid bytecode instructions.
- Correct type usage.
- Valid operand-stack operations.
- Correct control-flow and stack-map constraints.
- Other structural and safety requirements.

If verification fails, JVM may throw a VerifyError.

### 2. Preparation

During preparation:

JVM allocates memory for static fields and assigns their default values.

Example:

```java
class Student {

    static int age = 21;

}
```

During preparation:

```text
age = 0
```

The explicit initialization to 21 happens during the initialization phase.

### 3. Resolution

During resolution:

Symbolic references in the runtime constant pool are resolved into direct references where required.

For example, a class may refer to another class or method using symbolic names.

JVM resolves those references when needed.

Resolution can happen lazily rather than all at once.

## C. Initialization

During initialization:

- Static field initializers are executed.
- Static initialization blocks are executed.
- Static initialization happens according to Java initialization rules.

Example:

```java
class Student {

    static int age = 21;

    static {

        System.out.println("Static block executed");

    }

    public static void main(String[] args) {

        System.out.println(age);

    }

}
```

Output:

```text
Static block executed
21
```

### Complete Class Loading Flow

```text
       CLASS LOADING
             |
             v
          LOADING
             |
             v
          LINKING
             |
      +------+------+
      |      |      |
      v      v      v
  VERIFY PREPARE RESOLVE
             |
             v
       INITIALIZATION
             |
             v
       CLASS READY
```

Note: Resolution may happen lazily, and the JVM specification allows certain flexibility in when it occurs.

---

# 6. Bytecode Verifier

The Bytecode Verifier is an important part of JVM verification.

Its purpose is to check whether bytecode follows the rules required for safe JVM execution.

Example:

```java
class Demo {

    public static void main(String[] args) {

        int a = 10;

        System.out.println(a);

    }

}
```

The generated bytecode is checked before it is accepted for execution.

### Why is verification important?

Imagine someone creates an invalid or malicious class file.

JVM should not blindly execute arbitrary instructions.

Verification helps prevent invalid bytecode operations and type-safety violations.

**Remember:**

Class Loader loads the class.

Bytecode Verifier checks bytecode validity.

---

# 7. Runtime Data Areas – JVM Memory Management

Runtime Data Areas are memory areas used during Java program execution.

They are divided into:

1. Shared memory areas.
2. Per-thread memory areas.

## JVM Memory Architecture

```text
          JVM RUNTIME DATA AREAS
                    |
        +-----------+-----------+
        |                       |
        v                       v
   SHARED AREAS           PER-THREAD AREAS
        |                       |
   +----+----+          +-------+-------+
   |         |          |       |       |
   v         v          v       v       v
  HEAP    METHOD       STACK    PC    NATIVE
          AREA                 REGISTER STACK
```

## A. Heap Area

Heap is the runtime memory area where objects and arrays are generally allocated.

Example:

```java
class Student {

    int age = 21;

    public static void main(String[] args) {

        Student s1 = new Student();

    }

}
```

Here:

```java
new Student();
```

Creates a Student object, generally allocated in heap memory.

### Important Points

- Heap is shared among JVM threads.
- Objects and arrays are generally allocated here.
- Garbage Collector primarily manages heap object memory.
- Heap size can be configured using JVM options.

## B. Method Area

Method Area is a logical JVM runtime memory area shared among threads.

It stores class-level runtime structures such as:

- Class metadata.
- Method information.
- Runtime constant pools.
- Field information.
- Method bytecode.

In HotSpot JVM, class metadata is primarily stored in native memory through an implementation called Metaspace.

Do not confuse the specification-level Method Area with a specific physical memory implementation.

## C. Java Stack

Each Java thread has its own Java stack.

Whenever a method is invoked, a stack frame is created.

A stack frame contains information such as:

- Local variables.
- Operand stack.
- Dynamic linking information.
- Method execution information.

Example:

```java
class Demo {

    public static void main(String[] args) {

        int a = 10;

        calculate();

    }

    static void calculate() {

        int b = 20;

    }

}
```

When main() calls calculate():

1. A frame is created for main().
2. Another frame is created for calculate().
3. calculate() finishes.
4. Its frame is removed.
5. Execution continues in main().

### Stack Diagram

```text
       JAVA STACK
      +-----------+
      |           |
      | calculate |
      |  b = 20   |
      +-----------+
      |           |
      |   main    |
      |  a = 10   |
      +-----------+
```

The active method's frame is at the top.

## D. PC Register

PC stands for Program Counter.

Each JVM thread has its own PC register.

It tracks the address or position of the JVM instruction currently being executed by that thread.

## E. Native Method Stack

It supports the execution of native methods.

Native methods are methods implemented using languages such as C or C++ instead of Java.

---

# 8. Stack vs Heap Memory

This is one of the most important Java interview topics.

Example:

```java
class Student {

    int age = 21;

    public static void main(String[] args) {

        Student s1 = new Student();

    }

}
```

Conceptually:

- s1 reference → Local variable in main() stack frame.
- Student object → Heap memory.

### Comparison

| Stack                                  | Heap                                       |
| -------------------------------------- | ------------------------------------------ |
| Each thread has its own stack          | Shared among threads                       |
| Stores method frames                   | Stores objects and arrays                  |
| Stores local variables                 | Stores object instance data                |
| Frames are removed when methods return | Objects are reclaimed when eligible for GC |
| Has limited per-thread size            | Has configurable heap size                 |

Important: JVM implementations can optimize object allocation, but the above model is the correct starting point for understanding Java memory.

---

# 9. Execution Engine

The Execution Engine is responsible for executing the bytecode instructions.

Its major components include:

1. Interpreter.
2. JIT Compiler.
3. Garbage Collector.

## A. Interpreter

Interpreter executes bytecode instructions.

Example:

```java
class Demo {

    public static void main(String[] args) {

        int a = 10;

        int b = 20;

        int sum = a + b;

        System.out.println(sum);

    }

}
```

The interpreter executes the required bytecode instructions.

It enables execution without waiting for the entire application to be compiled into native machine code.

## B. JIT Compiler

JIT stands for Just-In-Time Compiler.

It improves application performance by compiling frequently executed code into native machine code at runtime.

### Why do we need JIT?

Imagine a method is called thousands of times.

If the JVM interprets that method repeatedly, execution can involve additional interpretation overhead.

JIT identifies frequently executed code, commonly called hot code, and compiles suitable portions into native machine code.

The compiled code can then be reused.

### Example

```java
class Demo {

    static void calculate() {

        int a = 10;

        int b = 20;

        int c = a + b;

    }

    public static void main(String[] args) {

        for (int i = 0; i < 100000; i++) {

            calculate();

        }

    }

}
```

The JVM may identify calculate() as frequently executed code and compile it using JIT.

### Interpreter vs JIT Compiler

| Interpreter                               | JIT Compiler                                |
| ----------------------------------------- | ------------------------------------------- |
| Executes bytecode                         | Compiles selected bytecode into native code |
| Can start executing immediately           | Requires compilation work                   |
| Repeated interpretation can have overhead | Compiled code can be reused                 |
| Useful for initial execution              | Helps improve performance of hot code       |

Important: JIT does not necessarily compile every method. Compilation decisions depend on runtime profiling and JVM implementation.

---

# 10. Garbage Collector (GC)

Garbage Collector is responsible for automatically reclaiming memory occupied by objects that are no longer reachable.

Example:

```java
class Demo {

    public static void main(String[] args) {

        Student s1 = new Student();

        s1 = null;

    }

}

class Student {
}
```

Initially:

```java
Student s1 = new Student();
```

An object is created.

Then:

```java
s1 = null;
```

The reference s1 no longer points to the object.

If no other reachable reference points to that object, it becomes eligible for garbage collection.

### Why do we need Garbage Collection?

Without automatic memory management, programmers would need to manage object memory manually.

Garbage Collection helps reduce memory-management errors and reclaim memory from unreachable objects.

### Important Points

1. GC is automatic.
2. GC primarily manages heap object memory.
3. Unreachable objects become eligible for collection.
4. GC does not guarantee immediate removal.
5. We cannot guarantee exactly when GC will execute.

---

# 11. Java Native Interface (JNI)

JNI stands for Java Native Interface.

It provides a mechanism through which Java code can interact with native code written in languages such as C and C++.

Why do we need JNI?

Sometimes an application needs to access:

- Existing native libraries.
- Operating-system-specific functionality.
- Native performance-sensitive functionality.

JNI provides a bridge between Java code and native code.

---

# 12. Native Method Libraries

Native Method Libraries contain native code required by applications that use native methods.

These libraries may be written in C, C++ or other supported native languages.

JNI provides the interface through which Java interacts with these native libraries.

---

# 13. Complete Java Execution Architecture

Let's connect everything.

```text
              SOURCE CODE
               Demo.java
                   |
                   v
             JAVA COMPILER
                 javac
                   |
                   v
              BYTECODE
               Demo.class
                   |
                   v
             JAVA LAUNCHER
                  java
                   |
                   v
                  JVM
                   |
        +----------+----------+
        |                     |
        v                     v
   CLASS LOADER        RUNTIME DATA AREAS
        |                     |
        v                     |
   LINKING AND                 |
   INITIALIZATION              |
        |                     |
        +----------+----------+
                   |
                   v
            EXECUTION ENGINE
                   |
          +--------+--------+
          |        |        |
          v        v        v
      INTERPRETER  JIT      GC
          |
          v
      EXECUTION
          |
          v
        OUTPUT
```

JNI and native libraries support Java applications that interact with native code.

---

# 14. Important Interview Questions

### Basic Level

1. What is JVM?
2. What is JDK?
3. What is JRE?
4. What is the difference between JDK and JRE?
5. What is JVM architecture?
6. What is Class Loader?
7. What are the three main types of Class Loaders?
8. What is bytecode verification?
9. What is the purpose of the Interpreter?
10. What is JIT?

### Intermediate Level

11. Explain the three phases of class loading.
12. What happens during the preparation phase?
13. What happens during class initialization?
14. What is the difference between stack and heap?
15. What is Method Area?
16. What is Metaspace?
17. What is PC Register?
18. What is Native Method Stack?
19. What is Garbage Collection?
20. When does an object become eligible for garbage collection?

### Advanced Level

21. What is the difference between Interpreter and JIT Compiler?
22. How does JIT improve Java performance?
23. What is hot code?
24. What is the Runtime Constant Pool?
25. What is symbolic reference resolution?
26. What is JNI?
27. What happens if bytecode verification fails?
28. Why is Java considered platform-independent?
29. Does JVM allocate all objects physically on the heap in every implementation?
30. Why is Garbage Collection not guaranteed to happen immediately?

---

# 15. Practical Assignments

### Assignment 1: Identify Java Tools

Run these commands:

```bash
java -version

javac -version

where java

where javac
```

Write down what each command tells you.

### Assignment 2: Observe Compilation

Create:

```java
class Test {

    public static void main(String[] args) {

        System.out.println("Learning JVM");

    }

}
```

Compile:

```bash
javac Test.java
```

Observe the generated `.class` file.

### Assignment 3: Observe Class Loading

Run:

```bash
java -verbose:class Test
```

Observe the class-loading information printed by the JVM.

### Assignment 4: Understand Memory

Create two objects:

```java
class Student {

    int age;

    public static void main(String[] args) {

        Student s1 = new Student();

        Student s2 = new Student();

        s1.age = 21;

        s2.age = 22;

        System.out.println(s1.age);

        System.out.println(s2.age);

    }

}
```

Understand:

- How many objects are created?
- Where are objects generally allocated?
- Where are s1 and s2 references stored?
- Are the two objects the same object?

### Assignment 5: Static Initialization

```java
class Test {

    static int number = 100;

    static {

        System.out.println("Static block executed");

    }

    public static void main(String[] args) {

        System.out.println(number);

    }

}
```

Understand the initialization order.

---

# 16. Quick Revision Table

| Component           | Responsibility                               |
| ------------------- | -------------------------------------------- |
| JDK                 | Development toolkit                          |
| JRE                 | Runtime environment                          |
| JVM                 | Executes bytecode                            |
| Class Loader        | Loads class definitions                      |
| Verification        | Checks bytecode validity                     |
| Preparation         | Allocates static fields and assigns defaults |
| Resolution          | Resolves symbolic references                 |
| Initialization      | Executes static initialization               |
| Heap                | Stores objects and arrays generally          |
| Stack               | Stores method frames                         |
| Method Area         | Stores class-level runtime structures        |
| PC Register         | Tracks current JVM instruction position      |
| Native Method Stack | Supports native method execution             |
| Interpreter         | Executes bytecode                            |
| JIT Compiler        | Compiles hot code into native code           |
| Garbage Collector   | Reclaims memory from eligible objects        |
| JNI                 | Connects Java with native code               |

---

# 17. LESSON 02 COMPLETION CHECKLIST

- [ ] Understand JDK, JRE and JVM.
- [ ] Understand the difference between JDK, JRE and JVM.
- [ ] Understand JVM architecture.
- [ ] Understand Class Loader.
- [ ] Understand Bootstrap, Platform and Application Class Loaders.
- [ ] Understand Loading, Linking and Initialization.
- [ ] Understand Verification, Preparation and Resolution.
- [ ] Understand Runtime Data Areas.
- [ ] Understand Stack and Heap.
- [ ] Understand Method Area and Metaspace.
- [ ] Understand PC Register.
- [ ] Understand Interpreter.
- [ ] Understand JIT Compiler.
- [ ] Understand Garbage Collection.
- [ ] Understand JNI and Native Libraries.
- [ ] Complete all practical assignments.
- [ ] Answer interview questions independently.

---

# FINAL LEARNING GOAL

After completing this lesson, I should be able to explain:

1. What happens internally when I execute `java Demo`.
2. How JVM loads a class.
3. How bytecode gets verified.
4. How classes get initialized.
5. How JVM memory is organized.
6. How Interpreter and JIT execute Java code.
7. How Garbage Collection manages object memory.

**NEXT LESSON: LESSON 03 – JAVA MEMORY MANAGEMENT: STACK, HEAP, OBJECTS, REFERENCES, STATIC VARIABLES AND STRING POOL.**
