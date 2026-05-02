# Simple Wallet

This repository serves as the central hub for the **Simple Wallet** ecosystem. It orchestrates two "microservices" to demonstrate an event-driven banking architecture.

## Architecture Overview
*   **Simple Wallet API:** The core service handling user registration, JWT-based security, and balance transfers.
*   **Notification Service:** An independent consumer that processes transaction events and simulates user alerts.
*   **RabbitMQ:** The message broker facilitating asynchronous communication between services.
*   **PostgreSQL:** Relational persistence for user accounts and transaction history.

## 🛠️ Tech Stack
*   **Java 26 / Spring Boot**
*   **RabbitMQ** (AMQP Protocol)
*   **PostgreSQL**
*   **Docker & Docker Compose**
*   **Git Submodules**

## 🚦 Key Features Demonstrated
*   **Event-Driven Communication:** Transactions trigger messages to a RabbitMQ exchange.
*   **Fault Tolerance:** If the Notification Service fails, messages are safely queued in RabbitMQ and processed automatically upon recovery.
*   **Containerization:** The entire environment is reproducible with a single command.
*   **Security:** Stateless authentication using JWT.

## 📦 Getting Started

### Prerequisites
*   Docker & Docker Compose
*   Git

### Installation
Since this project uses **Git Submodules**, you must clone it recursively to pull the source code for all services:

```bash
git clone --recursive https://github.com/om1cael/simple_wallet.git
cd simple_wallet
```

### Running the System
Build and start all containers (API, Consumer, Database, and Broker) in detached mode:

```bash
docker-compose up --build -d
```

The API will be reachable at `http://localhost:8080`.

> **The Transaction Flow:**
> 1. User requests a transfer via **Wallet API**.
> 2. API validates the **JWT** and balance.
> 3. Transaction is saved to **PostgreSQL**.
> 4. A `Transaction Event` is published to **RabbitMQ**.
> 5. **Notification Service** consumes the event and logs the alert.
