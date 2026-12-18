# Personal Finance Assistant

![Java](https://img.shields.io/badge/Java-17+-ED8B00)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36)
![JUnit](https://img.shields.io/badge/JUnit-5-25A162)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
[![Java CI](https://github.com/Ayshahriz77/personal-finance-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/Ayshahriz77/personal-finance-assistant/actions/workflows/ci.yml)

A Java-based personal finance and budgeting application featuring explainable spending analysis, budget monitoring, and personalized savings recommendations through a console application and an interactive web dashboard.

## Features

- Income and expense management
- Manual and automatic transaction categorization
- Monthly budget monitoring
- Unusual spending detection and alerts
- Savings goal management
- Prioritized savings recommendations
- Configurable analysis strategies
- Interactive web dashboard and console interface

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 17+ | Core application logic |
| Maven | Build and dependency management |
| JUnit 5 | Automated testing |
| HTML, CSS, JavaScript | Web interface |
| Java HTTP Server | Local web server |
| BigDecimal | Precise monetary calculations |

## Architecture and Design

The application follows object-oriented programming principles and separates financial domain models, analysis strategies, services, and user interfaces.

The Strategy design pattern allows different implementations of transaction categorization, spending analysis, and savings recommendations to be selected at runtime.

### Design Principles

- Encapsulation
- Abstraction
- Inheritance
- Polymorphism
- Separation of concerns
- Extensibility

## Explainable Decision Support

The application uses transparent, configurable financial rules rather than external AI services or machine learning models.

Each recommendation and spending alert is generated from identifiable rules.

## Getting Started

### Prerequisites

- Java Development Kit 17 or later
- Apache Maven

### Build

    mvn compile

### Run the Web Application

    java -cp target/classes FinanceServer

Open http://localhost:8080 in your browser.

### Run the Console Application

    java -cp target/classes FinanceApplication

### Run Demonstration Scenarios

    java -cp target/classes FinanceApplication --demo

## Testing

The project contains 57 JUnit tests and 16 additional standalone validation checks.

Test coverage includes:

- Transactions and account balances
- Budget calculations
- Spending thresholds and alerts
- Financial goals
- Recommendation strategies
- Boundary conditions and invalid inputs

Run the JUnit test suite:

    mvn test

## Project Structure

| Path | Description |
| --- | --- |
| src/ | Java application source code |
| tests/ | Automated tests and fixtures |
| web/ | Web interface |
| pom.xml | Maven configuration |
| .gitignore | Git exclusion rules |

## Current Limitations

- Financial data is stored in memory.
- The application runs locally.
- Recommendations are rule-based.

## Contributors

- Aicha Hriz
- Malek Omri
- Yomna Brahmi
- Rihem Abdelmoumen

## Academic Context

Developed for the Object-Oriented Programming course at Tunis Business School, University of Tunis.

**Instructor:** Ameni Azzouz

**Academic Year:** 2026-2027

## Documentation

The technical report includes the system architecture, UML class diagrams, object-oriented design, analysis rules, and testing methodology.

[Read the Technical Report](docs/Project_Report.pdf)
