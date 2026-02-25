# 🏋️ FitZone Premium — Advanced Gym Management System (C++ OOP)

FitZone Premium is a console-based C++ application that simulates a gym membership management system.

This version demonstrates **advanced Object-Oriented Programming concepts**, including:

- Inheritance
- Polymorphism
- Abstract classes
- Dynamic memory management
- Rule of Three (deep copy)
- Operator overloading
- Virtual functions
- Recommendation engine
- Regex validation

This project was built for educational purposes to practice advanced C++ design patterns and memory-safe object management.

---

## 🚀 Features

### 🔹 Main Menu
- Register new client (with validation)
- Authenticate client (phone + password)
- Display all clients
- Admin special bonus
- Exit system

### 🔹 Client Menu
- View profile
- Add balance
- Purchase subscription
- Activate subscription
- Change password
- Get automatic subscription recommendation

---

## 🏗️ Architecture Overview

### 🔸 Abstract Base Class: `Abonament`

Defines the base subscription interface.

#### Attributes:
- Type
- Duration (months)
- Price
- Status (`NEPROCURAT`, `PROCURAT`, `ACTIV`, `EXPIRAT`)
- Purchase / activation / expiration dates

#### Pure Virtual Methods:
```cpp
virtual double calculeazaPretDiscount(double procentDiscount) const = 0;
virtual string afiseazaTip() const = 0;
virtual void afiseazaBeneficii() const = 0;
virtual Abonament* clone() const = 0;

This makes Abonament an abstract class.

🔹 Derived Subscription Types
✅ AbonamentFitness

Full gym access

Sauna access

Weekly trainer session

✅ AbonamentPiscina

Unlimited pool access

Swimming lessons

Aqua aerobics

✅ AbonamentCombinant

Fitness + Pool

Swimming courses

Trainer sessions

Sauna & hydrotherapy

Each derived class:

Overrides virtual methods

Implements clone() for deep copying

Demonstrates runtime polymorphism

🧠 Polymorphism

Subscriptions are handled via:

Abonament* abonament;

This allows:

Dynamic binding

Runtime method resolution

Safe copying using clone()

🛠 Rule of Three (Memory Safety)

Class Client implements:

Copy Constructor

Copy Assignment Operator

Destructor

Ensuring deep copy of subscription pointer.

Client(const Client& other);
Client& operator=(const Client& other);
~Client();

This prevents:

Memory leaks

Double deletion

Shallow copy errors

🤖 Recommendation Engine
RecomandareAbonament (Abstract Interface)
MotorRecomandari (Concrete Implementation)

Uses age-based logic to recommend:

Under 16 → Pool subscription

16–30 → Fitness subscription

30+ → Combined subscription

Returns a cloned subscription object to preserve ownership safety.

🔥 Operator Overloading
In Abonament

== → Compare type and duration

> → Compare by price

<< → Stream output

In Client

+= → Add balance

-= → Deduct balance

< → Compare by age

== → Compare by phone

<< → Print client summary

In Sala

[] → Access client by index

() → Search client by phone

! → Check if full

int() → Convert to number of clients

✅ Input Validation
Phone Format

Accepted:

+373XXXXXXXX

0XXXXXXXX

Date Format
YYYY-MM-DD

(Format validation only)

🧾 Memory Management

Subscriptions stored via raw pointers

Safe cloning through virtual clone()

Destructor cleans allocated memory
