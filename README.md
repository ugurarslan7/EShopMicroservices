# EShop Microservices

An online shop split into four .NET 8 services, with an API gateway and a Razor Pages storefront. I built it while taking the course *.NET 8 Microservices: DDD, CQRS, Vertical/Clean Architecture*.

```mermaid
flowchart LR
    Web[Shopping.Web] --> Gateway[YARP gateway]
    Gateway --> Catalog
    Gateway --> Basket
    Gateway --> Ordering
    Basket -- gRPC --> Discount
    Basket -- checkout event --> MQ{{RabbitMQ}}
    MQ --> Ordering
    Catalog --- C[(PostgreSQL)]
    Basket --- B[(PostgreSQL)]
    Basket --- R[(Redis)]
    Discount --- D[(SQLite)]
    Ordering --- O[(SQL Server)]
```

| Service | Structure | Main libraries |
|---|---|---|
| [Catalog](src/Services/Catalog/Catalog.API) | Vertical slices | Carter, MediatR, Marten |
| [Basket](src/Services/Basket/Basket.API) | Vertical slices | Marten, Redis cache, MassTransit |
| [Discount](src/Services/Discount/Discount.Grpc) | gRPC service | EF Core, SQLite |
| [Ordering](src/Services/Ordering) | Clean Architecture and DDD | EF Core, MediatR, MassTransit |

## Where to look

- **Checkout across services.** [Basket](src/Services/Basket/Basket.API/Basket/CheckoutBasket/CheckoutBasketHandler.cs) publishes `BasketCheckoutEvent`, and [Ordering](src/Services/Ordering/Ordering.Application/Orders/EventHandlers/Integration/BasketCheckoutEventHandler.cs) turns it into an order. The two services never call each other directly.
- **Caching without touching the repository.** [`CachedBasketRepository`](src/Services/Basket/Basket.API/Data/CachedBasketRepository.cs) wraps the real repository and adds Redis.
- **Shared rules.** Validation and logging run as MediatR behaviors in [`BuildingBlocks`](src/BuildingBlocks/BuildingBlocks/Behaviors).
- **Rate limiting at the edge.** The [gateway](src/ApiGateways/YarpApiGateway/Program.cs) allows 5 ordering requests per 10 seconds.

## Run it

You need Docker Desktop and Visual Studio 2022 on Windows. Visual Studio sets up the HTTPS certificates that the containers use.

1. Open `src/eshop-microservices.sln`.
2. Set `docker-compose` as the startup project and run it.

| | Address |
|---|---|
| Shop | https://localhost:6065 |
| Gateway | http://localhost:6004 |
| RabbitMQ | http://localhost:15672 (guest / guest) |

The passwords in the compose file are for local use only.
