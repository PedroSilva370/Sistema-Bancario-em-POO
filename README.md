```markdown
# Banking System (Python)

## Overview

This project is a simple banking system developed in Python using Object-Oriented Programming (OOP). It simulates essential banking operations such as account creation, deposits, withdrawals, and transaction history management.

The project was developed as part of a learning experience with Digital Innovation One (DIO), focusing on clean code structure, abstraction, and practical application of core Python concepts.

Learn more about DIO: https://www.dio.me/en

---

## Features

- Creation of new users (clients)
- Creation of bank accounts
- Deposit operations
- Withdrawal operations with limits
- Transaction history (account statement)
- Listing of all accounts

---

## Technologies

- Python 3
- Object-Oriented Programming (OOP)
- Abstract Base Classes (ABC)

### Libraries Used

- `datetime`
- `textwrap`
- `abc`

---

## Project Structure

| Class            | Description |
|------------------|------------|
| `Cliente`        | Base class for clients |
| `PessoaFisica`   | Represents individual clients |
| `Conta`          | Base class for bank accounts |
| `ContaCorrente`  | Current account with limits |
| `Historico`      | Stores transaction history |
| `Transacao`      | Abstract class for transactions |
| `Saque`          | Handles withdrawal operations |
| `Deposito`       | Handles deposit operations |

---

## How It Works

The system runs in a loop with an interactive menu:

```

[d] Deposit
[s] Withdraw
[e] Statement
[nc] New account
[lc] List accounts
[nu] New user
[q] Quit

```

Users interact with the system via terminal input, selecting options and providing the required data.

---

## Learning Objectives

This project demonstrates:

- Application of object-oriented design
- Use of inheritance and abstraction
- Encapsulation of business rules
- Transaction handling and validation
- Modular and organized code structure

---

## Possible Improvements

- Support for multiple accounts per user with account selection
- Data persistence using files or databases
- Improved input validation and error handling
- Development of a graphical or web-based interface

---

## Author

Pedro Gaudencio

Developed as part of studies with Digital Innovation One (DIO).
```
