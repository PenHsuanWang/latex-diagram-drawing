# Complex Layouts: The "Spaghetti" Problem

When system architectures grow beyond simple 1-to-1 relationships, automatic layout engines often break down. This example demonstrates a classic scenario: **An Event-Driven Microservices Architecture with a Feedback Loop.**

## The Scenario

1. A **Mobile Client** sends a request to the **API Gateway**.
2. The Gateway routes traffic to the **Order Service**.
3. The Order Service communicates with an **Inventory Service** and a **Payment Service**.
4. Both Order and Payment services publish events to a central **Kafka Event Bus**.
5. A **Notification Service** consumes these events and pushes an email/alert back to the **Mobile Client**.

This creates two massive problems for algorithmic layouts:
1. **The Hub (Kafka):** Multiple nodes pointing to one central node causes diagonal line crossings.
2. **The Feedback Loop:** The Notification Service pointing *back* to the Client creates a cyclic dependency, which usually breaks Top-Down (TD) or Left-Right (LR) hierarchical constraints.

---

## ❌ The Mermaid Approach (Loss of Control)

In Mermaid, we just list the connections.

```mermaid
graph TD
    Client[Mobile Client] --> API[API Gateway]
    API --> Order[Order Service]
    Order --> Inventory[Inventory Service]
    Order --> Payment[Payment Service]
    Order --> Kafka[Kafka Event Bus]
    Payment --> Kafka
    Kafka --> Notif[Notification Service]
    Notif --> Client
```

**What goes wrong here?**
* **The Giant Loop:** Because `Notif --> Client` exists, Mermaid's engine gets confused about the "top" and "bottom" of the graph. It will likely draw a huge, ugly line slashing straight through the middle of the diagram, or warp the horizontal alignment of the API Gateway and Services to accommodate the loop.
* **Loss of Grouping:** You logically know that Order, Inventory, and Payment are "Core Services" that should sit together, but Mermaid might scatter them based on line optimization algorithms.

---

## ✅ The LaTeX Approach (Surgical Routing)

With our LaTeX toolkit, we don't just declare relationships; we architect the physical space on the canvas. 

We can deliberately place the components in a "U-shape" workflow:
* **Entry/Exit Column:** Client and Notification.
* **Routing Column:** API Gateway and Kafka.
* **Core Logic Column:** The Microservices.

More importantly, we can use **Orthogonal lines (`|-`, `-|`)** and **Relative Pathing (`++(x,y)`)** to draw the cyclic feedback loop cleanly around the *outside* of the diagram, avoiding any overlapping spaghetti lines.

See `complex-layout.tex` for the implementation.
