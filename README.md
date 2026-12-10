# 🛍️ AmazonDemo: Full-Stack E-Commerce Platform

An Amazon-style online store built with **ASP.NET Core MVC (.NET 9)** and **Entity Framework Core**. It has separate experiences for customers, sellers and admins, real-time customer support, Stripe checkout and an AI shopping assistant.

> Built as a team project during the **ITI Full Stack .NET** scholarship.

## 🌐 Live demo

🔗 http://amazoclone.runasp.net/

## 🚀 Features

### 🛒 Customers
- Product catalog with categories, images, size and color variants, and customer reviews with seller replies
- Shopping cart and wishlist
- Checkout with **Stripe** payments
- Order history and tracking
- Sign in with **Google** or with an email and password (ASP.NET Core Identity)

### 💬 Support
- Real-time chat between customers and support agents with **SignalR**
- AI shopping assistant that answers product questions through an LLM API

### 🏪 Sellers
- Seller dashboard for managing their own products and orders

### 📊 Admins
- Dashboard with store statistics
- Management of products, categories, sellers, users and customer-service conversations
- Recycle bin that restores soft-deleted records

## 🛠️ Tech stack

| Layer | Technologies |
|---|---|
| Backend | ASP.NET Core MVC (.NET 9), C#, Entity Framework Core, AutoMapper, Repository pattern |
| Frontend | Razor views, HTML5, CSS3, JavaScript, jQuery, Bootstrap |
| Database | SQL Server |
| Authentication | ASP.NET Core Identity, Google OAuth |
| Real time | SignalR |
| Payments | Stripe |
| AI | LLM chat API, called from the server |

## 🏁 Getting started

### Prerequisites
- .NET 9 SDK
- SQL Server or LocalDB
- A Stripe test account, Google OAuth credentials and an LLM API key, to enable those features

### Setup

```bash
git clone https://github.com/Esmael-Mahmoud/AmazonDemo.git
cd "AmazonDemo/Final project"
```

Keys are **not** stored in `appsettings.json`. Set them with .NET User Secrets:

```bash
dotnet user-secrets init
dotnet user-secrets set "Authentication:Google:ClientId" "<your-client-id>"
dotnet user-secrets set "Authentication:Google:ClientSecret" "<your-client-secret>"
dotnet user-secrets set "Stripe:SecretKey" "<your-stripe-test-secret-key>"
dotnet user-secrets set "Stripe:PublishableKey" "<your-stripe-test-publishable-key>"
dotnet user-secrets set "OpenAI:GrokKey" "<your-llm-api-key>"
```

Then create the database and run the app:

```bash
dotnet ef database update
dotnet run
```

Seed data is in `Dummy Data.sql` at the repository root.
