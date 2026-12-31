# Abanoub Nabil

**Full Stack .NET Developer · C# · ASP.NET Core · Angular**

I build APIs and dashboards for teams managing subscriptions, payments and deliveries. I’m based in Egypt and open to full-stack .NET and backend roles, including remote work.

[Connect on LinkedIn](https://www.linkedin.com/in/abanoub-nabile200016/) · [Explore my E-Commerce API](https://github.com/AbanoubNabil1234/E-Commerce/tree/main/src/ECommerce.API/Controllers)

## MealMate · Client project in Kuwait

**One family payment, separate meal plans.** Each person can choose a different schedule. If two families try to reserve the last available places, the checkout must keep each booking together.

I built the backend, designed the database and developed two Angular dashboards in a three-person team. The platform is in testing.

| Challenge | What I built |
| --- | --- |
| Limited capacity | PostgreSQL row locks and EF Core transactions reserve places for the whole family or roll back the booking. |
| Interrupted checkout | The API reuses pending Payzah invoices and verifies payments on the server. |
| Live delivery tracking | SignalR updates driver locations on Google Maps. After reconnecting, the dashboard fetches the latest trip details. |

## Public code

**[E-Commerce](https://github.com/AbanoubNabil1234/E-Commerce) · C# and .NET**  
Explore the [order controllers](https://github.com/AbanoubNabil1234/E-Commerce/tree/main/src/ECommerce.API/Controllers/Orders) and [inventory controllers](https://github.com/AbanoubNabil1234/E-Commerce/tree/main/src/ECommerce.API/Controllers/Inventory), or see how the [solution separates the API, application, domain and infrastructure layers](https://github.com/AbanoubNabil1234/E-Commerce/tree/main/src).

**[Zadana Delivery](https://github.com/AbanoubNabil1234/zadana_delivery) · Flutter and Dart**  
The [shared Flutter code](https://github.com/AbanoubNabil1234/zadana_delivery/tree/main/lib/core) covers networking, localization, dependency injection and reusable widgets.

## Tools I use

- **Backend and data** — ASP.NET Core Web API, Entity Framework Core, PostgreSQL, SQL Server, SignalR
- **Frontend** — Angular, TypeScript, RxJS, Angular Signals
- **Testing and delivery** — xUnit, Testcontainers, Docker, GitHub Actions
