# .NET Web API Template

A layered ASP.NET Core Web API to use as a starting point. It ships with one worked example, a `Category` resource with full CRUD, that shows how a request moves through each layer.

## Stack

ASP.NET Core 3.1, Entity Framework Core 3.1 (in-memory provider) and AutoMapper.

> .NET Core 3.1 is out of support. Upgrade the target framework before using this in production.

## Structure

| Folder | Responsibility |
| --- | --- |
| `Controllers/` | HTTP endpoints and status codes |
| `Resources/` | Request and response shapes, kept separate from the domain models |
| `Mapping/` | AutoMapper profiles between resources and models |
| `Domain/` | Models, plus the service and repository interfaces |
| `Services/` | Business logic |
| `Persistence/` | EF Core context, repositories and unit of work |

## Design choices

- **Interfaces live in `Domain/`**, so services depend on abstractions rather than on EF Core.
- **Unit of work:** repositories only track changes, and the service decides when to save.
- **Response objects:** services return a success flag and message, so failed writes don't surface as exceptions in controllers.
- **In-memory database:** the API runs with no setup. Swap the provider in `Startup.cs` to use a real one.

## Run it

Requires the .NET Core 3.1 SDK.

```bash
git clone https://github.com/Kenny-Rogers/dotnet-web-api-template-v2.git
cd dotnet-web-api-template-v2
dotnet run --project WebProject.Template
```

The API listens on `https://localhost:5001` and `http://localhost:5000`, with two seeded categories.

## Endpoints

| Method | Path | Action |
| --- | --- | --- |
| GET | `/api/categories` | List categories |
| GET | `/api/categories/{id}` | Get one category |
| POST | `/api/categories` | Create a category |
| PUT | `/api/categories/{id}` | Rename a category |
| DELETE | `/api/categories/{id}` | Delete a category |

`POST` and `PUT` take `{ "name": "Bakery" }` (required, up to 30 characters).

## Not included yet

Authentication, automated tests and endpoints for the `Product` model.
