# Payment Gateway System

A production-grade, full-stack payment gateway platform designed with real-world industry standards. The system supports multiple payment methods (Card & UPI), provides a hosted checkout flow, and includes a powerful merchant dashboard for managing payments and integrations.

## 🚀 Key Features

* **Support for Multiple Payment Options**: Processes payments using Credit Cards, Debit Cards, and UPI.
* **Asynchronous Payment Processing**: Leverages Redis-backed queues and background workers to handle payments and refunds reliably.
* **Hosted Checkout Flow**: A secure, embeddable checkout page integrated through a custom-built SDK.
* **Merchant Dashboard**:
  * Live tracking and monitoring of all payment transactions.
  * Secure webhook setup using HMAC-based verification.
  * Webhook event logs with the ability to retry failed deliveries.
  * Integrated API documentation for easy developer onboarding.
* **Security-First Architecture**:
  * API access secured using API Key and Secret authentication.
  * Webhook signature validation using HMAC-SHA256.
  * Idempotency support to prevent duplicate payment processing.
* **Microservices Architecture**: Each service runs in its own container and is orchestrated using Docker Compose.

## 🛠 Technology Stack

* **Backend**: Java 17, Spring Boot, Spring Data JPA, Hibernate, Redisson (Redis client).
* **Frontend**: React, Axios, and Vanilla CSS with a modern, premium user interface.
* **Infrastructure & DevOps**: PostgreSQL, Redis, Docker, and Docker Compose.

## 📦 Getting Started

### Prerequisites

* Docker and Docker Desktop
* Node.js (optional, for frontend development)
* Java 17 and Maven (optional, for backend development)

### Running the Application

1. Clone the repository to your local machine.
2. Launch the entire application stack using:

   ```bash
   docker-compose up --build
````

3. Once running, access the services at:

   * **Merchant Dashboard**: `http://localhost:3000`
   * **Checkout Page**: `http://localhost:3001`
   * **Backend API Server**: `http://localhost:8000`

## 📄 API Documentation

Comprehensive API documentation is available directly within the Merchant Dashboard under the **API Documentation** section.

---

## 👤 Project Owner

**GitHub Repository**:
[https://github.com/JAHNAVISINDHU/async-payment-gateway](https://github.com/JAHNAVISINDHU/async-payment-gateway)

Developed and maintained as a full-stack payment gateway system showcasing real-world payment flows, secure transaction handling, and scalable microservices architecture.

```
