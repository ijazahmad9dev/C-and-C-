# ATM System (OOP Based)

A C++ implementation of an Automated Teller Machine (ATM) simulation using Object-Oriented Programming (OOP) principles. This project covers the four pillars of OOP: encapsulation, inheritance, polymorphism, and abstraction.

## Features
- **User Authentication**: Secure login using account number and PIN (stored in text files).
- **Balance Inquiry**: View the current balance of the authenticated account.
- **Cash Withdrawal**: Withdraw money from the account (with balance and dispenser limits).
- **Cash Deposit**: Deposit funds into the account.
- **File-based Persistence**: Account data and transaction history are managed via file I/O instead of a traditional database.

## Project Structure
- `Person.h/cpp`: Manages user information and authentication.
- `MainManu.h/cpp`: Handles the user interface and menu options.
- `Balance.h/cpp`: Manages balance inquiries.
- `WithdrawCash.h/cpp`: Handles the logic for withdrawing funds.
- `DepositCash.h/cpp`: Handles the logic for depositing funds.
- `semesterProject.cpp`: The main entry point of the application.
- `ReadAccountNo.txt`: Simulation of a database for account numbers.
- `ReadPinNo.txt`: Simulation of a database for PINs.

## How to Compile and Run

### Prerequisites
- A C++ compiler (e.g., `g++`)

### Compilation
Compile all source files together:
```bash
g++ semesterProject.cpp Person.cpp MainManu.cpp Balance.cpp WithdrawCash.cpp DepositCash.cpp -o atm_system
```

### Execution
Run the compiled executable:
```bash
./atm_system
```

## UI Hardware Emulation
- **Screen**: Simulated using terminal output.
- **Keypad**: Simulated using terminal input.
- **Cash Dispenser/Deposit Slot**: Abstracted within the withdrawal and deposit logic.

---
**Author:** Ijaz Ahmad
