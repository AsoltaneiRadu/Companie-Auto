🚗 Car Rental Management System – C# OOP Project
📌 Overview

This project represents a Car Rental Management System developed in C#, based on Object-Oriented Programming (OOP) principles.

The application simulates the activity of a company that offers cars for reservation and rental, allowing management of vehicles, clients, and rental operations.

The project was built as part of an academic assignment focused on applying OOP concepts in a structured and scalable manner.

🎯 Objectives

Implement core OOP principles (Encapsulation, Abstraction, Inheritance, Polymorphism)

Model a real-world car rental company

Separate business logic from file handling and console interaction

Practice working with interfaces and modular architecture

🏗️ Project Structure

The project is structured into multiple classes, each with a well-defined responsibility:

🔹 Core Domain Classes

Masini.cs – Base class for vehicles

Standard.cs – Standard vehicle type (inherits from Masini)

Electric.cs – Electric vehicle type (inherits from Masini)

Client.cs – Client entity

Admin.cs – Administrator entity

Companie.cs – Core company logic and management

Inchirieri.cs – Rental operations handling

🔹 Operations & Utilities

ContClientiOperatii.cs – Client account operations

FisiereOperatii.cs – File management logic

🔹 Interfaces (Abstraction Layer)

IConsole.cs – Console interaction abstraction

IFileSystem.cs – File system abstraction

ILogger.cs – Logging abstraction

🔹 Entry Point

Program.cs – Application entry point

🧠 OOP Concepts Used

✔ Encapsulation – Private fields with controlled access
✔ Inheritance – Vehicle types extend base class
✔ Polymorphism – Different car types handled uniformly
✔ Abstraction – Interfaces used for decoupling logic
✔ Separation of Concerns – Business logic separated from infrastructure

⚙️ Technologies Used

C#

.NET

Console Application

File-based data handling

🚀 Features

Vehicle management (Standard & Electric cars)

Client management

Rental creation and tracking

File operations for data persistence

Modular architecture using interfaces

Logging system abstraction

▶️ How to Run

Open the project in Visual Studio.

Build the solution.

Run the project from Program.cs.

📚 Educational Purpose

This project was developed for academic purposes to demonstrate understanding of:

Object-Oriented Design

Layered Architecture

Clean Code principles

Interface-based programming

👤 Author

Student project – Year II
Faculty of Automatic Control and Computer Science
