# 💳 Cuenta Bancaria

[![Issues](https://img.shields.io/github/issues/Skorpion02/Cuenta_Bancaria?style=flat-square)](https://github.com/Skorpion02/Cuenta_Bancaria/issues)
[![Forks](https://img.shields.io/github/forks/Skorpion02/Cuenta_Bancaria?style=flat-square)](https://github.com/Skorpion02/Cuenta_Bancaria/network/members)
[![Stars](https://img.shields.io/github/stars/Skorpion02/Cuenta_Bancaria?style=flat-square)](https://github.com/Skorpion02/Cuenta_Bancaria/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Skorpion02/Cuenta_Bancaria?style=flat-square)](https://github.com/Skorpion02/Cuenta_Bancaria/commits/main)
[![License](https://img.shields.io/github/license/Skorpion02/Cuenta_Bancaria?style=flat-square)](LICENSE)
[![Java](https://img.shields.io/badge/Java-11%2B-red?logo=java&style=flat-square)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square&logo=github)](https://github.com/Skorpion02/Cuenta_Bancaria/pulls)

---

> **A simple object-oriented Java console application to simulate a personal bank account, featuring user management, transaction recording, and exception handling.**

---

## 🚀 Features

- **User Management:** Create and validate user data, including name, age, and Spanish DNI format.
- **Account Operations:** Deposit (Ingreso) and withdraw (Gasto) money with real-time balance updates.
- **Exception Handling:** Custom `GastoException` for insufficient funds—program continues gracefully.
- **Transaction History:** Track and retrieve all income and expenses.
- **Inheritance:** `Gasto` and `Ingreso` inherit from `Dinero`, promoting clean OOP design.
- **Console Menu:** Interactive, step-by-step menu for user actions.
- **Polished Output:** Clean, user-friendly string representations for all entities.

---

## 🏗️ Class Structure

- **Usuario:** Handles user data and DNI validation.
- **Dinero:** Base class for all money movements.
- **Ingreso & Gasto:** Represent income and expense, inherit from Dinero.
- **Cuenta:** Manages user account, balance, and movement history.
- **Main:** Application entry point, console menu, and control flow.

---

## 📝 Example Usage

1. **User Creation:**  
   - Input: Name, Age, DNI (validated: 8 digits + 1 letter, optional dash)
   - Example: `78844112L` or `78844112-L`

2. **Account Actions:**  
   - Add income: Updates balance
   - Add expense: Checks balance, throws `GastoException` if insufficient funds
   - View all incomes/expenses
   - See current balance and user info

3. **Menu Example:**  
   ![Java](https://github.com/Skorpion02/Cuenta_Bancaria/blob/main/Java.jpg)

4. **Exit Message:**  
   ```
   Fin del programa.
   Gracias por utilizar la aplicación.
   ```

---

## 🗂️ Project Structure

```
Cuenta_Bancaria/
├── src/
│   ├── Usuario.java
│   ├── Dinero.java
│   ├── Ingreso.java
│   ├── Gasto.java
│   ├── Cuenta.java
│   ├── GastoException.java
│   └── Main.java
├── Java.jpg
├── README.md
```

---

## 💡 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Skorpion02/Cuenta_Bancaria.git
   cd Cuenta_Bancaria
   ```

2. **Compile and Run**
   ```bash
   javac src/*.java
   java src.Main
   ```

3. **Follow prompts in the console menu.**

---

## 🤝 Contributing

Contributions, ideas, and feature requests are welcome!

- Check [issues](https://github.com/Skorpion02/Cuenta_Bancaria/issues)
- Open a [pull request](https://github.com/Skorpion02/Cuenta_Bancaria/pulls)
- ⭐ Star this repo to show support!

---

## 📬 Contact

- **Author:** [Skorpion02](https://github.com/Skorpion02)
- **Repository:** [Cuenta_Bancaria](https://github.com/Skorpion02/Cuenta_Bancaria)

---

## 📝 License

This project is licensed under the [MIT License](LICENSE).

---

⭐️ **If you found this project helpful, please give it a star!**

---

<div align="center">
  <b>Made with ❤️ by Skorpion02</b>
</div>
