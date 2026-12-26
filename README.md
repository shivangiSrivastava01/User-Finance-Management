# User Finance Management System

Personal finance microservices system to manage budgets and expenses, with notifications when an expense exceeds the allocated budget.

## Services
- `user-service` (8083) — user creation/management
- `budget-service` (8080) — budgets
- `expense-service` (8081) — expenses
- `notification-service` (8082) — email notifications

## Tech stack
Java, Spring Boot microservices, Maven, Swagger/OpenAPI, Postman collection included.

## Setup
1. Clone the repository.
2. Configure each service via environment variables (database/mail credentials — never commit secrets).
3. Start each service from its directory: `mvn spring-boot:run`
4. Create a user first, then budgets and expenses.

## API docs
- User: http://localhost:8083/swagger-ui.html
- Budget: http://localhost:8080/swagger-ui.html
- Expense: http://localhost:8081/swagger-ui.html
- Notification: http://localhost:8082/swagger-ui.html

Import `User-Finance-Management.postman_collection.json` into Postman to test the APIs.
