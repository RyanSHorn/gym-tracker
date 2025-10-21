# ARCHITECTURE

Blazor UI -> ASP.NET CORE API -> Entity Framework -> SQL-LITE DB

## Layered Design
- **Client (Blazor)** – UI components and pages
- **API** – Exposes REST endpoints for workouts, exercises, and analytics
- **Core** – Entities, DTOs, and domain logic
- **Infrastructure** – EF Core and database context

## Dependencies
- .NET 8
- Entity Framework Core
- SQLite (local) → optional PostgreSQL (cloud)
- Chart.js via Blazor wrapper
- NUnit/BUnit for testing