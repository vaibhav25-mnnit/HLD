# 🖥️ Client–Server Architecture in High-Level Design (HLD)

![Client server img](./resources/client-server.jpg)

---

## 📌 What is Client–Server Architecture?

Client–Server architecture is a fundamental design model where:

- **Client** → Sends requests
- **Server** → Processes requests and returns responses

### 🔄 Basic Flow

```
Client → Request → Server
Client ← Response ← Server
```

---

## 🧠 Key Components

### 1. Client

- Frontend (Web / Mobile)
- Sends HTTP requests
- Examples: Browser, Mobile Apps

---

### 2. Server

- Backend system
- Handles business logic
- Interacts with database, cache, etc.

---

### 3. Network

- Communication medium (Internet)
- Protocols: HTTP, HTTPS, TCP/IP

---

## 🏗️ Types of Client–Server Architecture

### 1. Two-Tier Architecture

```
Client ↔ Server (DB included)
```

- Simple
- Limited scalability

---

### 2. Three-Tier Architecture (Most Common)

```
Client → Application Server → Database
```

- Clear separation of concerns:

  - Presentation Layer (Client)
  - Business Logic (Server)
  - Data Layer (DB)

---

### 3. N-Tier Architecture

```
Client → Load Balancer → Services → Cache → Database
```

- Used in large-scale systems
- Highly scalable and flexible

---

## 🔄 Request–Response Cycle

```
1. Client sends request (GET /api/data)
2. Server processes request
3. Server fetches data (Cache/DB)
4. Server sends response (JSON/HTML)
```

---

## 🔑 Key Concepts in HLD Context

### 1. Stateless vs Stateful

#### Stateless (Preferred)

- No client state stored on server
- Each request is independent

✔ Easy scaling
✔ Works well with load balancing

---

#### Stateful

- Server stores session info

❌ Hard to scale
👉 Requires sticky sessions

---

### 2. Scalability

- Horizontal scaling (add servers)
- Use Load Balancers for distribution

---

### 3. Fault Tolerance

- If one server fails → others handle traffic
- Achieved using redundancy and failover

---

### 4. Security

- Use HTTPS
- Authentication (JWT, OAuth)
- Authorization controls

---

## ⚙️ Real-World Example (E-commerce)

```
User (Client)
   ↓
Load Balancer
   ↓
Application Server
   ↓
Cache (Redis)
   ↓
Database
```

---

# ⚖️ Advantages & Disadvantages

## ✅ Advantages

### 1. Centralized Control

- Manage logic and data on server
- Easy updates and maintenance

---

### 2. Scalability

- Add more servers to handle traffic
- Supports high-load systems

---

### 3. Better Security

- Data stored on server
- Clients don’t directly access DB

---

### 4. Maintainability

- Clear separation of concerns
- Easier debugging and upgrades

---

### 5. Resource Sharing

- Multiple clients use same server resources

---

### 6. Supports Distributed Systems

- Easy transition to microservices and cloud

---

## ❌ Disadvantages

### 1. Single Point of Failure

- Server crash → system down

👉 Solution: Replication + Failover

---

### 2. Server Overload

- High traffic → bottleneck

👉 Solution: Load balancing + Auto scaling

---

### 3. Network Dependency

- Requires stable internet

---

### 4. Latency

- Delay due to request-response cycle

👉 Solution: Caching, CDN

---

### 5. Higher Infrastructure Cost

- Requires servers, monitoring, scaling tools

---

### 6. Complexity at Scale

- Harder with:

  - Distributed systems
  - Data consistency
  - Microservices

---

## 🆚 Monolith vs Client–Server

| Feature     | Monolith   | Client–Server |
| ----------- | ---------- | ------------- |
| Structure   | Single app | Distributed   |
| Scalability | Limited    | High          |
| Flexibility | Low        | High          |

---

## 🎯 Interview Tips

When explaining in interviews:

- Start with **basic flow**
- Move to **3-tier architecture**
- Mention **stateless design**
- Add **load balancing**
- Discuss **scaling & fault tolerance**
- Always mention **trade-offs**

---

## 🧾 One-Line Summary

👉 **Client–Server = Clients send requests, servers process them, system scales with multiple servers**

---
