# Finora: Personal Finance Tracker

**Finora** is a personal finance web application for tracking income, expenses and categories. Each user has a private account with their own categories and transactions, a dashboard that summarizes the current month, and server-generated charts that show where the money comes from and where it goes.

It is a server-rendered Spring Boot application: pages are built with Thymeleaf, data is stored in PostgreSQL through Spring Data JPA, and charts are drawn as PNG images with JFreeChart.

[![Watch the Finora demo](docs/demo-preview.svg)](https://arianadaboc.github.io/finance-tracker/demo.html)

<p align="center">
  <a href="https://arianadaboc.github.io/finance-tracker/demo.html"><b>Watch the demo</b></a> (2 min, plays in the browser)
  &nbsp;·&nbsp;
  <a href="Finora-Technical-Documentation.pdf"><b>Technical documentation</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/arianaDaboc/finance-tracker/releases/tag/v2.0.0"><b>Release v2.0.0</b></a>
</p>

---

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Routes](#routes)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [Documentation](#documentation)

## Features

- **Secure accounts**: registration and sign-in with Spring Security. Passwords are hashed with BCrypt and usernames must be unique.
- **Per-user data**: every category and transaction belongs to the signed-in user, and only the owner can delete them.
- **Categories**: create custom categories, each marked as either income or expense, and delete the ones you no longer need.
- **Transactions**: record income and expenses with an amount, type, category, date (defaults to today) and an optional description. Transactions are listed newest first.
- **Dashboard**: for the current month it shows total income, total expenses and the net balance (income minus expenses), plus the total number of transactions and the five most recent ones.
- **Charts**: a pie chart of expenses by category and a bar chart of income by category for the current month, rendered server-side as PNG images with JFreeChart.
- **Responsive interface** with an editorial "ledger" design. Amounts are displayed in RON.

## How it works

1. A new user creates an account on `/register` and is redirected to the sign-in page.
2. After signing in, the user lands on the dashboard (`/dashboard`).
3. The user creates at least one category on `/categories` (for example "Salary" as income or "Groceries" as expense). The transaction form asks for a category, so this step comes first.
4. The user adds transactions on `/transactions`.
5. The dashboard totals and both charts are recalculated on every request from the transactions dated in the current calendar month.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 3.3.2, Spring Web, Spring Data JPA (Hibernate), Bean Validation |
| Security | Spring Security (form login, BCrypt), Thymeleaf Spring Security extras |
| Frontend | Thymeleaf templates, HTML, CSS |
| Database | PostgreSQL |
| Charts | JFreeChart 1.5.4 |
| Build | Maven, Lombok, Spring Boot DevTools |

## Architecture

The application follows a classic layered structure. Controllers handle HTTP requests and choose a view, services hold the business logic, and repositories talk to the database.

```text
Browser
  |
  v
Controllers (Auth, Dashboard, Transaction, Category, Chart)
  |
  v
Services (User, Transaction, Category, Chart)
  |
  v
Repositories (Spring Data JPA) --> PostgreSQL
```

- `UserService` implements Spring Security's `UserDetailsService`, so sign-in loads users straight from the database.
- `TransactionRepository` uses JPQL queries to sum amounts by type and by category for a date range. The dashboard and the charts both use these queries.
- `ChartController` streams the charts as `image/png` (480 x 360), and the dashboard page embeds them as images.

## Data model

| Entity | Table | Fields |
|---|---|---|
| `User` | `users` | `id`, `username` (unique), `password` (BCrypt hash) |
| `Category` | `categories` | `id`, `name`, `type` (`INCOME` or `EXPENSE`), `user_id` |
| `Transaction` | `transactions` | `id`, `amount`, `type` (`INCOME` or `EXPENSE`), `date`, `description`, `category_id`, `user_id` |

A user has many categories and many transactions. Each transaction belongs to one category. Deleting a user removes their categories and transactions.

## Routes

All routes except `/login`, `/register` and `/css/**` require a signed-in user. Forms are protected by Spring Security's CSRF tokens, which Thymeleaf adds automatically.

| Method | Path | Description |
|---|---|---|
| GET | `/` | Redirects to `/dashboard` |
| GET | `/login` | Sign-in page |
| POST | `/login` | Sign in (handled by Spring Security) |
| GET | `/register` | Registration page |
| POST | `/register` | Create an account |
| POST | `/logout` | Sign out |
| GET | `/dashboard` | Monthly summary, recent transactions and charts |
| GET | `/transactions` | List transactions and show the "add" form |
| POST | `/transactions` | Create a transaction |
| POST | `/transactions/{id}/delete` | Delete a transaction |
| GET | `/categories` | List categories and show the "create" form |
| POST | `/categories` | Create a category |
| POST | `/categories/{id}/delete` | Delete a category |
| GET | `/chart/expenses-by-category` | PNG pie chart of this month's expenses |
| GET | `/chart/income-by-category` | PNG bar chart of this month's income |

## Getting started

### Prerequisites

- Java 17 or newer
- Maven
- PostgreSQL

### 1. Create the database

```sql
CREATE DATABASE finance_tracker;
```

Tables are created and updated automatically by Hibernate on startup (`spring.jpa.hibernate.ddl-auto=update`), so no schema script is needed.

### 2. Configure the connection

The defaults are `jdbc:postgresql://localhost:5432/finance_tracker` with user `postgres` and password `postgres`. Override them with environment variables if needed:

```bash
export DB_URL=jdbc:postgresql://localhost:5432/finance_tracker
export DB_USERNAME=postgres
export DB_PASSWORD=your_password
```

On PowerShell use `$env:DB_PASSWORD="your_password"`.

### 3. Run

```bash
mvn spring-boot:run
```

Open <http://localhost:8080>, create an account, add a few categories and start adding transactions.

To build a runnable JAR instead:

```bash
mvn clean package
java -jar target/finance-tracker-0.0.1-SNAPSHOT.jar
```

## Configuration

Settings live in `src/main/resources/application.properties`.

| Property | Default | Environment variable |
|---|---|---|
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/finance_tracker` | `DB_URL` |
| `spring.datasource.username` | `postgres` | `DB_USERNAME` |
| `spring.datasource.password` | `postgres` | `DB_PASSWORD` |
| `spring.jpa.hibernate.ddl-auto` | `update` | |
| `server.port` | `8080` | |

## Project structure

```text
src/main/java/com/finance/tracker/
  FinanceTrackerApplication.java   Spring Boot entry point
  config/        Spring Security configuration (routes, form login, BCrypt)
  controller/    Auth, Dashboard, Transaction, Category and Chart controllers
  entity/        User, Transaction, Category, TransactionType
  repository/    Spring Data JPA repositories and aggregate queries
  service/       business logic and chart generation
src/main/resources/
  application.properties   database and server settings
  templates/     Thymeleaf pages (login, register, dashboard, transactions, categories)
  templates/fragments/     shared navigation bar
  static/css/    styles
docs/demo.html   video demo page (GitHub Pages)
DOCUMENTATION.html, Finora-Technical-Documentation.pdf   technical documentation
```

## Known limitations

- The dashboard and charts always show the current calendar month. There is no month picker yet.
- Transactions and categories can be created and deleted, but not edited.
- A category that still has transactions cannot be deleted until those transactions are removed, because the database keeps the link between them.
- The transaction type is chosen separately from the category, so the app does not stop an expense from being filed under an income category.
- The validation rules on the entities (positive amount, required category name) are not enforced on form submit, so the browser's `required` checks are the main input check.
- There are no automated tests yet.

## Documentation

- [Technical documentation (PDF)](Finora-Technical-Documentation.pdf): architecture, data model and implementation details
- [DOCUMENTATION.html](DOCUMENTATION.html): the same documentation as a web page
- [Video demo](https://arianadaboc.github.io/finance-tracker/demo.html): a full walkthrough of the application
