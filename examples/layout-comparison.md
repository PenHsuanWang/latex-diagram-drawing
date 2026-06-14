# Layout Control: Mermaid vs LaTeX

This example demonstrates the core philosophy of this project: **Absolute Layout Control**.

Imagine a common microservice architecture:
A User calls an API Gateway. The Gateway routes traffic to an Auth Service and an Order Service. Both services connect to a shared Database.

Ideally, we want a visually balanced, symmetrical diagram.

## The Mermaid Approach (Algorithmic Layout)

With Mermaid, you define relationships, and the rendering engine decides the placement.

```mermaid
graph TD
    User[User] --> API[API Gateway]
    API --> Auth[Auth Service]
    API --> Order[Order Service]
    API --> Extra[Extra Monitoring Node]
    Auth --> DB[(Database)]
    Order --> DB
```

**The Problem:**
Because Mermaid tries to optimize line routing automatically, the resulting diagram often lacks symmetry. The `Database` might be pushed awkwardly under one of the services, or the entire tree might become unbalanced. You cannot easily enforce a "cross-shaped" symmetrical skeleton.

## The LaTeX Approach (Absolute Control)

Using our custom LaTeX templates, you define spatial contracts between components. You can explicitly anchor the Database below the Gateway, and push the services to the sides.

See `layout-comparison.tex` for the implementation.
