# Java Full Stack Interview Prep

A structured collection of **Java 17 code examples, Data Structures & Algorithms, Low-Level Design (SOLID & Design Patterns), SQL practice, and Full-Stack interview notes** covering Core Java, Spring Boot, Hibernate/JPA, Microservices, Angular, and Docker.

---

## 🗺️ Study Roadmap

- **[Java Backend Interview Roadmap (6–8 Month Structured Timeline)](src/main/java/org/zaidism/roadmap.md)** — Week-by-week preparation plan from Core Java foundations to Spring Boot, System Design, and deployment.

---

## 📂 Repository Contents

All topics, runnable examples, and markdown notes live under [`src/main/java/org/zaidism`](src/main/java/org/zaidism):

| Topic | Path | Highlights |
| :--- | :--- | :--- |
| **Core Java** | [`corejava/`](src/main/java/org/zaidism/corejava) | [Core Java Notes](src/main/java/org/zaidism/corejava/core-java.md), Pass-by-Value, `equals()` & `hashCode()`, Serialization, Cloning (Shallow vs. Deep), `static` blocks/nested classes, Generics & Wildcards |
| **OOP Concepts** | [`oops/`](src/main/java/org/zaidism/oops) | [OOP Notes](src/main/java/org/zaidism/oops/object-oriented-programming.md), [Interface vs. Abstract Class](src/main/java/org/zaidism/oops/interfcae%20vs%20abrstract%20class.md), [Aggregation vs. Composition](src/main/java/org/zaidism/oops/Aggregation-vs-Composition.md), Inheritance types, Diamond Problem, Polymorphism & Overriding rules |
| **Strings & Generics** | [`strings/`](src/main/java/org/zaidism/strings), [`generics/`](src/main/java/org/zaidism/generics) | [String Notes](src/main/java/org/zaidism/strings/string.md), String Pool & Memory, String Comparisons, Generic Classes/Methods |
| **Exception Handling** | [`exception/`](src/main/java/org/zaidism/exception), [`corejava/exception/`](src/main/java/org/zaidism/corejava/exception) | [Exception Notes](src/main/java/org/zaidism/exception/exception.md), Checked vs. Unchecked, Custom Exceptions, Catch Block Ordering |
| **Collections Framework** | [`collection/`](src/main/java/org/zaidism/collection) | [Collections Notes](src/main/java/org/zaidism/collection/collections.md), Custom `ArrayList`, `HashMap` internals & Hash Collisions, Fail-Fast vs. Fail-Safe, `ConcurrentHashMap` vs. `Hashtable` |
| **Java 8+ & Functional Programming** | [`functionalprogramming/`](src/main/java/org/zaidism/functionalprogramming) | [Functional Programming Notes](src/main/java/org/zaidism/functionalprogramming/funtional-programming.md), Lambdas, Built-in Functional Interfaces (`Predicate`, `Function`, `Consumer`, `Supplier`), Method References, `Optional`, Stream API (`map`, `flatMap`, `filter`, `groupingBy`, `partitioningBy`) |
| **Multithreading & Concurrency** | [`multithreading/`](src/main/java/org/zaidism/multithreading) | [Multithreading Notes](src/main/java/org/zaidism/multithreading/Multithreading.md), Thread Creation, Synchronization, Inter-Thread Communication, Deadlock & Prevention, Daemon Threads, `AtomicInteger` |
| **Low-Level Design (SOLID & Patterns)** | [`design/`](src/main/java/org/zaidism/design) | Immutable Classes, [SOLID Principles](src/main/java/org/zaidism/design/lld/solid/solid.md) with Java demos, and [Design Patterns](src/main/java/org/zaidism/design/lld/designpattern) (Singleton, Enum Singleton, Builder, Factory, Abstract Factory, Facade, Observer, Strategy) |
| **Data Structures & Algorithms** | [`dsalgo/`](src/main/java/org/zaidism/dsalgo) | [DSA Theory](src/main/java/org/zaidism/dsalgo/theory.md), Arrays, Strings, [Linked Lists](src/main/java/org/zaidism/dsalgo/linkedlist.md), Recursion & Backtracking, Searching (Linear/Binary), Sorting (Bubble Sort), plus curated DSA problem sheets |
| **Coding Interview Programs** | [`interviewprograms/`](src/main/java/org/zaidism/interviewprograms) | 30+ hands-on interview problems: Two Sum, Anagrams, Palindrome, First Non-Repeating Char, Reverse Linked List, Binary Search Tree, Stack Middle Deletion, Multi-Criteria & Stream API problems |
| **Backend & Web Fundamentals** | [`backend/`](src/main/java/org/zaidism/backend) | [Understanding HTTP](src/main/java/org/zaidism/backend/01-Understanding-HTTP.md), [Routing](src/main/java/org/zaidism/backend/02-Routing.md) |
| **RDBMS & SQL** | [`dbms/`](src/main/java/org/zaidism/dbms) | [RDBMS Notes](src/main/java/org/zaidism/dbms/rdbms.md), [Employee SQL Practice Queries](src/main/java/org/zaidism/dbms/emp-practice.sql) & Schema |
| **Spring Boot, Microservices & Angular Q&A** | [`questions/`](src/main/java/org/zaidism/questions) | [Spring Boot Q&A](src/main/java/org/zaidism/questions/spring-boot-questions.text), [Hibernate & Spring Data JPA Q&A](src/main/java/org/zaidism/questions/hibernate-and-spring-data-jpa.text), [Microservices Architecture & Diagrams](src/main/java/org/zaidism/questions/microservices), [Angular Q&A](src/main/java/org/zaidism/questions/angular.text), [Real Interview Questions](src/main/java/org/zaidism/questions/Interview-question-asked.text) & [Interview Experience](src/main/java/org/zaidism/interview-exp-hyland.md) |
| **Docker Cheat Sheet** | [`docker-cheatshet-cmd.md`](src/main/java/org/zaidism/docker-cheatshet-cmd.md) | Essential Docker CLI commands for building, running, and managing containers |

---

## 🛠️ Prerequisites & Setup

- **Java:** JDK 17+
- **Build Tool:** Apache Maven 3.8+

### Clone & Build

```bash
git clone https://github.com/git-zaidism/java-full-stack-prep.git
cd java-full-stack-prep
mvn clean compile
```

You can open the project in **IntelliJ IDEA**, **Eclipse**, or **VS Code** and run any individual `.java` class with a `main` method directly to experiment with the examples.

---

## 🤝 Contributing

Feel free to fork this repository, add new interview questions, coding solutions, or topic notes, and open a Pull Request!
