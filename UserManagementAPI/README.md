# UserManagementAPI

A simple ASP.NET Core Web API for managing users.

## Features
- CRUD operations: GET, POST, PUT, DELETE
- Input validation for user data
- Logging middleware for request and response timing
- Swagger/OpenAPI documentation

## Endpoints
- `GET /api/users` - Get all users
- `GET /api/users/{id}` - Get a user by ID
- `POST /api/users` - Create a new user
- `PUT /api/users/{id}` - Update a user
- `DELETE /api/users/{id}` - Delete a user

## How to Run
1. Clone the repository
2. Open in Visual Studio or VS Code
3. Run the project (`dotnet run` or F5)
4. Navigate to `https://localhost:{PORT}/swagger` to view Swagger docs

## Middleware
- LoggingMiddleware logs every request method, path, response status, and duration

## Dependencies
- .NET 7
- Swashbuckle.AspNetCore for Swagger
