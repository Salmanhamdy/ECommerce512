# ECommerce512

An online store built with ASP.NET Core MVC. Customers browse products, fill a cart and pay with Stripe. Admins manage the catalogue and user roles.

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4) ![EF Core](https://img.shields.io/badge/EF%20Core-8.0-512BD4) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927) ![Stripe](https://img.shields.io/badge/Stripe-Checkout-635BFF)

## Features

**Customers**
- Search products and filter them by category and price, with paging
- Cart with stock checks when adding or increasing items
- Card payment through Stripe Checkout; a successful payment creates the order items, reduces stock and empties the cart in one database transaction

**Accounts**
- Registration with email confirmation, and login by email or username
- Four roles: SuperAdmin, Admin, Company and Customer

**Back office**
- Manage products (with image upload), categories and brands
- SuperAdmin can change user roles and lock or unlock accounts

## Structure

| Folder | Contents |
|---|---|
| `Areas/Customer` | Store pages, cart and checkout |
| `Areas/Admin` | Catalogue and user management |
| `Areas/Identity` | Registration, login and password reset |
| `Repositories` | Generic repository plus one per entity |
| `Data` / `Migrations` | EF Core context and migrations |

## Run it locally

You need the .NET 8 SDK, SQL Server and a free Stripe account in test mode.

```bash
git clone https://github.com/Salmanhamdy/ECommerce512.git
cd ECommerce512

dotnet user-secrets init
dotnet user-secrets set "Stripe:SecretKey" "<your Stripe test key>"
dotnet user-secrets set "Email:UserName" "<your Gmail address>"
dotnet user-secrets set "Email:Password" "<your Gmail app password>"

dotnet tool install --global dotnet-ef   # once
dotnet ef database update
dotnet run
```

The connection string points to a local SQL Server. To use another server, change it in both `appsettings.json` and `Data/ApplicationDbContext.cs`. No keys or passwords are stored in this repository.

## Next steps

- Finish the password reset flow (one-time code by email)
- Require an admin role on every back-office page
- Confirm payments with a Stripe webhook instead of the success page
- Read the connection string from configuration everywhere
- Add automated tests for the cart and checkout
