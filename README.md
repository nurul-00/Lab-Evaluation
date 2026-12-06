# Bookstore Management System — Java

<p align="center"><strong>An object-oriented Java lab project for modeling a bookstore domain.</strong></p>

## Table of Contents
- [Overview](#overview)
- [Project Objectives](#project-objectives)
- [Domain Model](#domain-model)
- [Object-Oriented Concepts](#object-oriented-concepts)
- [Repository Structure](#repository-structure)
- [Technology](#technology)
- [Getting Started](#getting-started)
- [Build and Run](#build-and-run)
- [How to Explore the Code](#how-to-explore-the-code)
- [Learning Outcomes](#learning-outcomes)
- [Scope and Limitations](#scope-and-limitations)
- [Possible Extensions](#possible-extensions)
- [License](#license)

## Overview
**Bookstore Management System** is a Java academic/lab project organized around the core entities of a bookstore. The repository contains classes representing books, printed and electronic book variants, customers, orders, and bookstore operations.

The purpose of this project is to practice modeling a small real-world domain using Java classes and object-oriented programming. It is intended as a learning and demonstration project; the exact behavior of each workflow should be confirmed by reading the source.

## Project Objectives
- Represent bookstore concepts as separate Java classes.
- Model different kinds of books.
- Represent customers and order-related information.
- Practice collaboration between domain objects.
- Organize a small Java project into understandable source files.

## Domain Model
The visible source files identify these main concepts:

| Class / File | Responsibility suggested by its name |
|---|---|
| `Book.java` | Common book representation |
| `PrintedBook.java` | Printed-book variant |
| `EBook.java` | Electronic-book variant |
| `Customer.java` | Customer representation |
| `Order.java` | Order-related data or behavior |
| `Bookstore.java` | Bookstore-level operations |

These names describe the domain organization, not a guarantee that every commercial bookstore workflow is implemented.

## Object-Oriented Concepts
The project provides an opportunity to study:
- **Classes and objects:** representing books, customers, and orders.
- **Encapsulation:** keeping related data and behavior together.
- **Inheritance:** modeling specialized book types where the source defines a parent-child relationship.
- **Composition and collaboration:** connecting orders with customers and books.
- **Method design:** assigning behavior to the class that owns the relevant data.

When reviewing or extending the code, check the actual class declarations and method implementations rather than assuming a particular design pattern.

## Repository Structure
```text
Lab-Evaluation/
├── Book.java
├── PrintedBook.java
├── EBook.java
├── Customer.java
├── Order.java
├── Bookstore.java
├── BOOKSTORE FULL CODE/
└── README.md
```

The repository also includes a folder named `BOOKSTORE FULL CODE` containing additional project source/material. Review that folder to identify the intended complete execution flow and entry point.

## Technology
- Java
- Java Development Kit (JDK)
- Object-oriented programming
- Any Java IDE or terminal-based compiler

## Getting Started

### Prerequisites
1. Install a JDK compatible with the source.
2. Verify Java and the compiler are available:
   ```bash
   java -version
   javac -version
   ```
3. Clone the repository:
   ```bash
   git clone https://github.com/nurul-00/Lab-Evaluation.git
   cd Lab-Evaluation
   ```

## Build and Run
Open the project in IntelliJ IDEA, Eclipse, or VS Code with Java support. Identify the class containing the `main` method, then compile the required source files.

For a simple flat source layout, a possible compile command is:
```bash
javac *.java
```

Run the class that actually declares the entry point:
```bash
java <MainClassName>
```

The repository may contain more than one source set, so inspect the folder structure and imports before compiling all files together. The correct entry-point class is not assumed in this README.

## How to Explore the Code
A useful reading order is:
1. Start with `Book.java` to understand the common book representation.
2. Compare `PrintedBook.java` and `EBook.java` to see how book variants are modeled.
3. Read `Customer.java` to understand customer data.
4. Inspect `Order.java` to see how order information is represented.
5. Review `Bookstore.java` for the operations that coordinate the domain objects.
6. Inspect the additional source folder to identify the runnable program.

## Learning Outcomes
After studying the project, a learner should be able to explain how Java classes represent a domain, how related objects collaborate, and how inheritance or composition can be used to express relationships between different kinds of entities.

## Scope and Limitations
This repository is an academic/lab exercise. The visible file list does not establish the presence of a persistent database, authentication, inventory synchronization, payment processing, or a complete commercial ordering workflow. Verify these behaviors in source before describing them as implemented.

## Possible Extensions
- Add input validation for book and customer data.
- Separate domain models from console or UI interaction.
- Add unit tests for order calculations and book behavior.
- Introduce a repository layer if persistent storage is required.
- Add clear exception handling for invalid or missing records.
- Document a sample run using output captured from the actual application.

## License
No explicit open-source license is currently specified. Unless a license is added, the source remains subject to the repository owner's rights. Contact the owner before reuse or redistribution.
