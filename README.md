# Bank App (Core Java) 💳

A console-based banking application built using Core Java, following a layered architecture approach. The project simulates real-world banking operations such as account management, transactions, and customer handling.

---

## 🚀 Features

* Open new bank account
* Deposit money
* Withdraw money
* Transfer funds between accounts
* View account statement (transaction history)
* List all accounts
* Search accounts by customer name

---

## 🏗️ Architecture

This project follows a **layered architecture**:

* **Domain Layer** → Represents core entities (`Account`, `Customer`, `Transaction`)
* **Service Layer** → Contains business logic (`BankService`, `BankServiceImpl`)
* **Repository Layer** → Handles data storage (in-memory)
* **Exception Layer** → Custom exceptions for error handling
* **Utility Layer** → Validation and helper logic

---

## 📂 Project Structure

```
app/
├── Main.java
├── domain/
│   ├── Account.java
│   ├── Customer.java
│   ├── Transaction.java
│   └── Type.java
├── service/
│   ├── BankService.java
│   └── impl/
│       └── BankServiceImpl.java
├── repository/
│   ├── AccountRepository.java
│   ├── CustomerRepository.java
│   └── TransactionRepository.java
├── exceptions/
├── util/
```


---

## 🛠️ Tech Stack

* Java (Core Java)
* Object-Oriented Programming (OOP)
* Collections Framework (HashMap, List)

---

## 💡 Key Concepts Used

* Encapsulation, Abstraction, Polymorphism
* Interface & Implementation (Service Layer)
* Layered Architecture Design
* Custom Exception Handling
* In-memory data management using collections

---

## ▶️ How to Run

1. Clone the repository
2. Open in IntelliJ IDEA / Eclipse
3. Navigate to `Main.java`
4. Run the application

---

## 📸 Application Preview

![Console Output](assets/console.png)

---

## ⚠️ Limitations

* Data is stored in-memory (not persistent)
* No authentication system
* Console-based UI

---

## 🔮 Future Improvements

* Integrate database using JDBC + MySQL
* Convert to Spring Boot REST API
* Add authentication & authorization
* Build frontend UI (React / Web)

---

## 👨‍💻 Author

* Yash

---

## ⭐ Summary

This project demonstrates a strong foundation in Core Java and backend design principles, serving as a stepping stone toward building scalable backend systems using Spring Boot.
