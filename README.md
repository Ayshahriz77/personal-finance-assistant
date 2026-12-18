# personal-finance-assistant

A rule-based personal finance and budgeting application built with Java, OOP design patterns, and an interactive web interface.





\# Personal Finance Assistant



!\[Java](https://img.shields.io/badge/Java-17+-ED8B00?logo=openjdk)

!\[Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven)

!\[JUnit](https://img.shields.io/badge/JUnit-5-25A162?logo=junit5)

!\[Version](https://img.shields.io/badge/Version-1.0.0-blue)



A Java-based personal finance and budgeting application that provides explainable spending analysis, budget monitoring, and personalized savings recommendations through a console application and an interactive web dashboard.



\## Features



\- Income and expense management

\- Manual and automatic transaction categorization

\- Monthly budgets and expenditure tracking

\- Unusual spending detection and alerts

\- Savings goal management

\- Prioritized savings recommendations

\- Configurable financial analysis strategies

\- Interactive web interface and console application



\## Technology Stack



| Technology | Purpose |

|---|---|

| Java 17+ | Application logic |

| Maven | Build and dependency management |

| JUnit 5 | Automated testing |

| HTML, CSS, JavaScript | Web interface |

| Java HTTP Server | Local web server |

| BigDecimal | Precise monetary calculations |



\## Architecture and Design



The application follows object-oriented programming principles and separates financial domain models, analysis strategies, application services, and user interfaces.



The Strategy design pattern enables different implementations of transaction categorization, spending analysis, and savings recommendations to be selected at runtime.



Key design principles:



\- Encapsulation

\- Abstraction

\- Inheritance

\- Polymorphism

\- Separation of concerns

\- Extensibility through strategy interfaces



\## Explainable Decision Support



The application uses transparent, configurable financial rules rather than machine learning models or external AI services.



Each alert and recommendation is generated from identifiable rules, allowing users to understand the reasoning behind the application's suggestions.



\## Getting Started



\### Prerequisites



\- Java Development Kit (JDK) 17 or later

\- Apache Maven



\### Build the Application



```bash

mvn compile

```



\### Run the Web Application



```bash

java -cp target/classes FinanceServer

```



Open http://localhost:8080 in your browser.



\### Run the Console Application



```bash

java -cp target/classes FinanceApplication

```



\### Run Demonstration Scenarios



```bash

java -cp target/classes FinanceApplication --demo

```



\## Testing



The project includes 57 JUnit tests and 16 additional standalone validation checks covering:



\- Account balance and transaction validation

\- Budget calculations and spending thresholds

\- Financial goal progress

\- Recommendation strategies

\- Spending alerts

\- Boundary conditions and invalid inputs



Run the JUnit test suite:



```bash

mvn test

```



\## Project Structure



```text

personal-finance-assistant/

├── src/          # Java source code

├── tests/        # Automated tests and test fixtures

├── web/          # Web interface

├── pom.xml       # Maven configuration

├── .gitignore

└── README.md

```



\## Current Limitations



\- Financial data is stored in memory and resets when the application stops.

\- The application runs locally without external banking integrations.

\- Recommendations are rule-based, with no external AI dependencies.



\## Contributors



\- Aicha Hriz

\- Malek Omri

\- Yomna Brahmi

\- Rihem Abdelmoumen



\## Academic Context



Developed as part of the Object-Oriented Programming course at Tunis Business School, University of Tunis.



\*\*Instructor:\*\* Ameni Azzouz  

\*\*Academic year:\*\* 2026–2027



