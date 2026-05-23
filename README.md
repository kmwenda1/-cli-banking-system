# 🏦 CLI Banking System

A fully-featured, command-line banking application built in **Java 17** with **Maven**.  
Supports account creation, deposits, withdrawals, transfers, account statements, and **JSON file persistence** so your data survives restarts.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🆕 Create Account | Open a new account with an optional initial deposit |
| 📋 View All Accounts | List every account with ID, name, balance, and creation date |
| 🔍 Search by Name | Partial-match name search across all accounts |
| 💰 Deposit | Add funds to any account |
| 💸 Withdraw | Withdraw funds with insufficient-funds protection |
| 🔄 Transfer | Move money between two accounts atomically |
| 📄 Account Statement | Full transaction history for any account |
| 💡 Check Balance | Quick balance lookup by account ID |
| 💾 Persistence | All data saved automatically to `data/accounts.json` |

---

## 🛠️ Tech Stack

- **Java 17**
- **Maven 3.8+**
- **Gson 2.10** — JSON serialization/deserialization
- **JUnit 5** — Unit testing

---

## 🚀 Getting Started

### Prerequisites
- Java 17+: `java -version`
- Maven 3.8+: `mvn -version`

### Clone & Run
```bash
git clone https://github.com/YOUR_USERNAME/cli-banking-system.git
cd cli-banking-system
mvn compile exec:java
```

### Run Tests
```bash
mvn test
```

---

## 📁 Project Structure# -cli-banking-system
