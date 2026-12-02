# UNQ-Travel

Domain model for an online travel agency, written in **Java** with **JUnit** and **Mockito**. Final group project for the **Object-Oriented Programming II** course at Universidad Nacional de Quilmes (UNQ), Argentina.

The project focuses exclusively on the domain layer (no UI, no persistence, no frameworks) and its goal is to show the correct application of object-oriented design principles and design patterns in a realistic domain.

## Features

- **Catalog of services and packages**: individual services (lodging, flights, excursions, car rental) and tour packages that can contain other packages, with recursive price calculation and discounts at every level. Services support **dynamic attributes** (e.g. max capacity, pet policy) with type and required-field validation.
- **Booking lifecycle**: bookings change behavior according to their state (pending, confirmed, check-in, in progress, finished, cancelled), with refunds handled through credit vouchers and custom domain exceptions for invalid operations.
- **Transfer methods**: standard, VIP and meeting-point transfers, each with its own cost calculation.
- **Payment methods**: credit card, bank transfer and digital wallet, all following the same process (validate, reserve funds, execute, notify) with method-specific steps.
- **State-change notifications**: email, invoicing and loyalty subsystems react independently to booking state changes.
- **Catalog search**: simple criteria (name, max price, category, availability) that can be combined with AND, OR and NOT into queries of any depth.
- **Reports**: best-selling services, occupancy and provider exposure, exportable as plain text, CSV and HTML.

## Design patterns

| Pattern | Where | Purpose |
|---------|-------|---------|
| **Composite** | Catalog | Services and packages share the same interface, so nested packages are priced uniformly. |
| **Composite** | Search | AND, OR and NOT criteria contain other criteria, allowing arbitrarily nested queries. |
| **State** | Booking lifecycle | Each state defines which operations are valid and how cancellations and refunds behave. |
| **Strategy** | Transfer methods | Interchangeable cost calculation for each transfer type. |
| **Template Method** | Payment methods | Fixed payment process with method-specific steps and an overridable notification hook. |
| **Observer** | Notifications | Bookings announce state changes without depending on the subsystems that react to them. |
| **Visitor** | Reports | Report logic is decoupled from the output format (text, CSV, HTML). |

## UML

The full class diagram is available in [`docs/uml.svg`](docs/uml.svg) (editable source: [`docs/uml.drawio`](docs/uml.drawio)).

## Running the tests

Requirements: Java 17+ and Maven.

```bash
git clone https://github.com/tachylab/unq-travel.git
cd unq-travel
mvn test
```

The project can also be opened directly in IntelliJ IDEA, Eclipse or VS Code as a Maven project.

Unit tests use JUnit 5 and Mockito, reaching 95% coverage of the domain code.

## Authors

Developed by Franco Barigelli ([@tachylab](https://github.com/tachylab)) as part of a three-person team.
My main contributions: the service catalog with dynamic attributes, payment methods and catalog search.
