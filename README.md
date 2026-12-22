# 🏦 Simple Bank System (C++)

## 📖 Overview

This project — **Simple Bank System** — is a comprehensive C++ console application that simulates a multi-user bank management system.  

It combines **Client Management (CRUD)**, **Financial Transactions**, and **User & Role-Based Access Control** into one cohesive CLI system backed by persistent text-file storage.

---

## 🎯 Learning Purpose

This project was built as part of a structured C++ programming journey (inspired by **Dr. Abu Hadhoud** at [ProgrammingAdvices.com](https://www.programmingadvices.com)).

Through this project, we practice:
- Organizing a large procedural C++ application into modular functions and screens.
- Implementing **Role-Based Access Control (RBAC)** using **bitwise permission flags** (`enPermissions`).
- Managing relational text files (`Clients.txt` and `Users.txt`) using serialization and deserialization (`#//#` delimiter).
- Handling safe delete-marking, updates, searches, and transaction confirmations.

---

## 🔐 Login & Bitwise Permissions

On startup, the **Login Screen** authenticates staff users against `Users.txt`:
- Validates **Username** and **Password**.
- Loads the user's permission bitmask (`All = -1` or combinations of `1, 2, 4, 8, 16, 32, 64`).
- Restricts unauthorized access to protected screens with an **Access Denied** message.

---

## 📋 Main Menu & Subsystems

```text
===========================================
		Main Menue Screen
===========================================
	[1] Show Client List.
	[2] Add New Client.
	[3] Delete Client.
	[4] Update Client Info.
	[5] Find Client.
	[6] Transactions.
	[7] Mangme Users.
	[8] LogOut.
===========================================
```

---

## ⚙️ Core Features

### 👥 1️⃣ Client Management
- **Show Client List:** Displays all clients in a formatted table (`Account Number`, `Pin Code`, `Client Name`, `Phone`, `Balance`).
- **Add New Client:** Prevents duplicate Account Numbers and appends new records to `Clients.txt`.
- **Delete Client:** Finds the client, displays their card, asks for confirmation, and removes the record from file.
- **Update Client Info:** Modifies PIN code, name, phone, and balance with confirmation.
- **Find Client:** Searches by Account Number and prints the client's full details card.

---

### 💳 2️⃣ Transactions Menu
```text
===========================================
		Transactions Menue Screen
===========================================
	[1] Deposit.
	[2] Withdraw.
	[3] Total Balances.
	[4] Main Menue.
===========================================
```
- **Deposit:** Adds funds to a verified client account.
- **Withdraw:** Deducts funds after validating that the amount does not exceed the client's balance.
- **Total Balances:** Lists all client balances and calculates the bank's total balance sum.

---

### 🛡️ 3️⃣ Manage Users Menu
```text
===========================================
		Manage Users Menu Screen
===========================================
	[1] List Users.
	[2] Add New Users.
	[3] Delete Users.
	[4] Update Users.
	[5] Find Users.
	[6] Main Menue.
===========================================
```
- Full CRUD operations for system users (`Users.txt`).
- Interactive permission assignment (Full Access or granular permissions per module).

---

## 🔧 Technologies

- 💻 **C++ (Procedural / Functional Programming)**
- 🧱 File Handling (`fstream`) for `Clients.txt` & `Users.txt`
- 🔑 Bitwise Operators (`&`) for Permission Management
- 🧩 `struct`, `enum`, and `std::vector`
- 🧮 CLI (Console-Based Interface)

---

## 🏗️ Project Structure

```text
📂 Simple-Bank-System
┣ 📄 Simple-Bank-System.cpp
┣ 📄 Simple-Bank-System.slnx
┣ 📄 Simple-Bank-System.vcxproj
┣ 📄 Simple-Bank-System.vcxproj.filters
┗ 📄 README.md
```

---

## 💻 GitHub Repository
🔗 [github.com/Saud-Aqel/Simple-Bank-System](https://github.com/Saud-Aqel/Simple-Bank-System)
