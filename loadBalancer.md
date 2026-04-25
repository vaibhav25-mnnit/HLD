# 📦 Load Balancing in High-Level Design (HLD)

![Load Balancer img](./resources/load-balancer.png)

## 🔹 What is Load Balancing?

Load balancing is the process of distributing incoming client requests across multiple servers to:

- Improve performance ⚡
- Ensure high availability ✅
- Prevent server overload ❌
- Enable horizontal scaling 📈

### Without Load Balancer

User → Server (Overloaded ❌)

### With Load Balancer

User → Load Balancer → Multiple Servers ✅

---

## 🔹 Where it fits in System Design

Typical architecture:

Client → Load Balancer → Application Servers → Database

- Load balancer acts as a **traffic manager**
- It decides which server should handle each request

---

## 🔹 Types of Load Balancers

### 1. Layer 4 (Transport Layer)

- Works on IP + Port
- Very fast ⚡
- Less intelligent

**Use Case:**

- High-performance systems

---

### 2. Layer 7 (Application Layer)

- Works on HTTP/HTTPS
- Routes based on:
  - URL path
  - Headers
  - Cookies

**Example:**

- `/api` → Backend server
- `/images` → Image server

---

## 🔹 Load Balancing Algorithms

### 1. Round Robin

Requests distributed sequentially:

- Req1 → S1
- Req2 → S2
- Req3 → S3
- Req4 → S1

✔ Simple  
❌ Ignores server load

---

### 2. Least Connections

- Sends request to server with least active connections  
  ✔ Better for uneven load

---

### 3. IP Hash

- Same client → Same server  
  ✔ Useful for session consistency

---

### 4. Weighted Round Robin

- Servers with higher capacity get more traffic

Example:

- S1 (weight 3), S2 (weight 1)
- → S1 gets 3x traffic

---

## 🔹 Key Concepts

### 1. Health Checks

- Load balancer continuously monitors server health
- Removes unhealthy servers automatically

---

### 2. Sticky Sessions (Session Affinity)

- Same user routed to same server

❌ Reduces scalability

**Better Approach:**

- Use Redis / DB for session storage (stateless servers)

---

### 3. Auto Scaling

- Dynamically add/remove servers based on traffic

---

### 4. Failover

- If a server fails → traffic redirected automatically

---

## 🔹 Popular Load Balancing Tools

- NGINX
- HAProxy
- Apache HTTP Server
- AWS Elastic Load Balancer

---

## 🔹 Real-World Example

### E-commerce Search (Flipkart/Amazon)

User searches "iPhone":

Flow:

User -> Load Balancer -> Multiple Search Service Instances -> Cache (Redis) -> Database
