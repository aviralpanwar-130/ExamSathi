# Backend Rules

## Architecture
- Follow Modular Monolith + Layered Architecture
- Structure: Controller → Service → Repository → DB
- Keep modules independent (exam, user, search, etc.)

## Code Structure
- Do NOT write business logic in controllers
- Controllers should only handle request/response
- Business logic must be inside services
- Database queries must be inside repository layer only

## Principles
- Follow SOLID principles
- Use separation of concerns strictly
- Keep functions small and reusable
- Avoid tight coupling between modules

## TypeScript
- Use proper types/interfaces
- Avoid `any` unless absolutely necessary
- Define types for request/response

## Error Handling
- Use centralized error handling middleware
- Do NOT use try-catch everywhere unnecessarily
- Return meaningful error messages

## API Design
- Use RESTful conventions
- Use proper HTTP methods (GET, POST, PUT, DELETE)
- Use consistent response format

## Database
- Use Prisma ORM for queries
- Use raw SQL only when necessary
- Do not write DB logic outside repository layer

## Validation
- Validate inputs at controller level (or middleware)
- Never trust user input

## Logging
- Log important actions and errors
- Avoid excessive console logs in production

## Scalability
- Write code in a way that modules can be extracted into microservices later