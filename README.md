# Ride Sharing System - Assignment 5

This project implements a class-based Ride Sharing System in two languages:

- C++
- Smalltalk (GNU Smalltalk)

The project demonstrates three major object-oriented programming principles:

1. Encapsulation
2. Inheritance
3. Polymorphism

## Project Structure

```text
RideSharingSystem_Assignment5/
│
├── cpp/
│   └── main.cpp
│
├── smalltalk/
│   └── RideSharingSystem.st
│
└── README.md
```

## How to Run C++ Version

Open Command Prompt in the `cpp` folder and run:

```bash
g++ main.cpp -o RideSharingSystem
RideSharingSystem.exe
```

If using PowerShell:

```bash
g++ main.cpp -o RideSharingSystem
./RideSharingSystem.exe
```

## How to Run Smalltalk Version

Install GNU Smalltalk first. Then open Command Prompt in the `smalltalk` folder and run:

```bash
gst RideSharingSystem.st
```

## OOP Concepts Used

### Encapsulation
Driver and Rider store ride collections privately. Rides are added only through methods such as `addRide` and `requestRide`.

### Inheritance
`StandardRide` and `PremiumRide` inherit from the base `Ride` class.

### Polymorphism
Different ride types are stored in one list/collection and their own `fare` and `rideDetails` methods are called automatically.
