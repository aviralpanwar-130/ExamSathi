# Infra and DB Rules

# Database & Infrastructure Rules

## Database Design
- Use PostgreSQL as primary database
- Follow normalized schema design
- Avoid unnecessary duplication of data

## ORM Usage
- Use Prisma ORM
- Use raw SQL only for complex queries
- Keep queries optimized

## Data Management
- Separate hot and cold data strategy
- Avoid storing unnecessary large data

## Indexing
- Add indexes on frequently queried fields
- Avoid over-indexing

## Migrations
- Use Prisma migrations
- Never modify DB schema directly in production

## Docker
- Use Docker for all services (backend, DB)
- Use docker-compose for local development
- Keep services independent

## Environment Config
- Use `.env` files for configuration
- Never hardcode secrets

## Scalability
- Design system to support:
  - caching (Redis)
  - horizontal scaling
  - service separation later

## Reliability
- Use persistent volumes for DB
- Ensure DB data is not lost on restart

## Future Ready
- Keep infra flexible for:
  - cloud deployment
  - microservices transition