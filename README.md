# Go Banking System (Educational purposes only)

A simple banking backend built from scratch with **Go**, without using web frameworks such as Echo, Fiber, Gin, or similar frameworks.

The goal of this project is to understand how a banking backend works at a lower level by implementing the HTTP server, routing, database operations, transactions, and business logic directly in Go.

<p align="center">
  <img src="./assets/goBank.png" width="420" alt="Go Banking System">
</p>

## Overview

This project implements a basic banking system where users can create and manage bank accounts and transfer money between accounts.

The main focus of the project is on:

- Account management
- Banking transactions
- Money transfers between accounts
- PostgreSQL database operations
- Safe and atomic database transactions
- REST API development with Go
- Dockerized development environment

## Tech Stack

- **Go**
- **PostgreSQL**
- **Docker**
- **Docker Compose**
- **Go `net/http`**
- Minimal third-party dependencies

No major Go web framework is used.

## Features

### Account Management

The API will support operations such as:

- Create an account
- Get an account by ID
- List accounts
- Update account information
- Delete an account

### Transfers

Accounts will be able to transfer money to each other.

A transfer should:

1. Validate the sender account
2. Validate the receiver account
3. Check the sender's balance
4. Deduct money from the sender
5. Add money to the receiver
6. Record the transaction
7. Commit all operations atomically

If any part of the transfer fails, the entire database transaction should be rolled back.

### Transactions

The system will keep track of banking operations such as:

- Deposits
- Withdrawals
- Transfers
- Account balance changes

PostgreSQL transactions will be used to maintain consistency and prevent partial money transfers.
