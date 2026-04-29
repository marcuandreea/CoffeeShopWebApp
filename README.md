# Coffee Shop E-Commerce Website
ASP.NET MVC web application for a coffee shop. Customers can browse various types of coffee and espresso machines, read and leave product reviews, sign up for coffee subscriptions, and purchase products online using a shopping cart system. The project also includes user authentication, contact forms, and content management (CRUD) for products, users, and orders/subscriptions.

## Required software
- .NET SDK 8.0 (install the latest .NET 8 SDK from https://dotnet.microsoft.com)

## Dependencies
Below are all the NuGet dependencies explicitly defined in this project:
- Microsoft.AspNetCore.Identity.EntityFrameworkCore — 8.0.14
- Microsoft.EntityFrameworkCore — 8.0.14
- Microsoft.EntityFrameworkCore.SqlServer — 8.0.14
- Microsoft.EntityFrameworkCore.Tools — 8.0.14
- Npgsql.EntityFrameworkCore.PostgreSQL — 8.0.11

## Configuration
- Connection strings and application secrets are configured in the `mvc/appsettings.json` file.
- ASP.NET Core Identity is used for user management. A configured database is required to apply the migrations.

## Build & run (local development)
1. Open a terminal in the repository root (where the `.sln` file is located).
2. Restore packages:
   ```bash
   dotnet restore
   ```
3. Build the project:
   ```bash
   dotnet build
   ```
4. Run the project:
   ```bash
   dotnet run --project mvc
   ```
5. Open the browser on the configured port (see console output or `mvc/Properties/launchSettings.json`).

## Run tests
- To run all tests (if a test project is configured):
  ```bash
  dotnet test
  ```

## Example photos
<p align="center">
  <img src="wwwroot/examples/example%20(1).jpg" width="45%" alt="Screenshot 1" style="margin: 5px; border-radius: 8px;" />
  <img src="wwwroot/examples/example%20(2).jpg" width="45%" alt="Screenshot 2" style="margin: 5px; border-radius: 8px;" />
  <img src="wwwroot/examples/example%20(3).jpg" width="45%" alt="Screenshot 3" style="margin: 5px; border-radius: 8px;" />
  <img src="wwwroot/examples/example%20(4).jpg" width="45%" alt="Screenshot 4" style="margin: 5px; border-radius: 8px;" />
  <img src="wwwroot/examples/example%20(5).jpg" width="45%" alt="Screenshot 5" style="margin: 5px; border-radius: 8px;" />
  <img src="wwwroot/examples/example%20(6).jpg" width="45%" alt="Screenshot 6" style="margin: 5px; border-radius: 8px;" />
</p>
