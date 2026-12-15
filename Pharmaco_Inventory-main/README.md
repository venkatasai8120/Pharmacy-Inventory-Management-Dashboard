# 💊 Pharmacy Inventory Management Dashboard

A pharmacy inventory management application built with ASP.NET Core, Razor Pages, Entity Framework Core, and SQL Server. It provides tools for managing products, suppliers, orders, and inventory reports.

## Features

- **Product Management:** Add, view, update, and delete products.
- **Category Management:** Organize inventory into categories.
- **Supplier Management:** Maintain supplier information.
- **Order Management:** Create and manage orders.
- **Dashboard and Reports:** View inventory summaries and analytics.
- **User Management:** Manage application users.
- **Environment Configuration:** Configure database connections through environment variables.

## Screenshots

| Dashboard | Analytics | Product Management |
| --- | --- | --- |
| ![Dashboard](screenshots/dashboard.png) | ![Analytics](screenshots/analytics.png) | ![Products](screenshots/products.png) |

## Technologies Used

- C#
- ASP.NET Core and Razor Pages
- Entity Framework Core
- SQL Server
- Chart.js
- Tailwind CSS
- Visual Studio

## Getting Started

### Prerequisites

- .NET SDK matching the target framework in `Inventory_Management_Dashboard.csproj`
- SQL Server
- Entity Framework Core CLI tools compatible with the project
- Visual Studio or Visual Studio Code
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/venkatasai8120/Pharmacy-Inventory-Management-Dashboard.git
cd Pharmacy-Inventory-Management-Dashboard/Pharmaco_Inventory-main/Inventory_Management_Dashboard
```

### 2. Configure the Database

Create a `.env` file inside the application folder, using `.env.sample` as a reference.

Set your SQL Server connection string:

```dotenv
LOCAL_SQL_CONNECTION_STRING="Server=YOUR_MACHINE_NAME;Database=inventoryDB;Trusted_Connection=True;TrustServerCertificate=True"
```

Replace `YOUR_MACHINE_NAME` with your SQL Server instance name.

Keep actual credentials out of version control.

### 3. Restore Dependencies

```bash
dotnet restore
```

### 4. Apply Database Migrations

```bash
dotnet ef database update
```

Ensure SQL Server is running and the connection string is configured correctly.

### 5. Run the Application

```bash
dotnet run
```

Open the application URL printed in the terminal.

## Project Structure

```text
Pharmaco_Inventory-main/
├── Inventory_Management_Dashboard.sln
├── Inventory_Management_Dashboard/
│   ├── Data/
│   ├── Helpers/
│   ├── Migrations/
│   ├── Models/
│   ├── Pages/
│   ├── Properties/
│   ├── wwwroot/
│   ├── .env.sample
│   ├── appsettings.json
│   ├── Inventory_Management_Dashboard.csproj
│   ├── package.json
│   └── Program.cs
├── screenshots/
└── README.md
```

## Maintainer

**Venkata Sai Reddy Peddireddy**

- [LinkedIn](https://www.linkedin.com/in/venkatasaireddy-peddireddy/)
- [GitHub](https://github.com/venkatasai8120)

## Attribution

The supplied project README credits **Huzaifa Basharat** as the original developer.

## License

Retain applicable original copyright and license notices.
Third-party libraries remain subject to their respective licenses.
