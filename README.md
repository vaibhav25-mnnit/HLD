# 🏗️ High-Level Design (HLD) – Master Guide

---

## 📌 What is High-Level Design?

High-Level Design (HLD) is about designing the **overall architecture of a system** — focusing on:

* Scalability 📈
* Reliability ✅
* Performance ⚡
* Maintainability 🧩

👉 It defines **how components interact**, not low-level implementation.

---

## 🎯 Goal of HLD

Design systems that can:

* Handle millions of users
* Scale horizontally
* Recover from failures
* Deliver fast responses

---

## 🏛️ Basic Architecture

```id="k3s1x9"
Client → Load Balancer → Application Servers → Database
```

---

## 📚 HLD Topics Index

| #  | Topic                                                                | Description                             |
| -- | -------------------------------------------------------------------- | --------------------------------------- |
| 1  | [Client-Server Architecture](clientServer.md) | Basic building block of systems         |
| 2  | [Load Balancing](loadBalancer.md)                         | Distributes traffic across servers|

---

## 🧠 How to Study This Repo

1. Start with **Client-Server Architecture**
2. Move to **Load Balancing + Caching**
3. Learn **Database + Scaling**
4. Then cover **Advanced topics (CAP, Microservices, MQ)**

---

## 🚀 Interview Strategy

When solving HLD problems:

1. Clarify requirements
2. Estimate scale (users, QPS)
3. Draw high-level architecture
4. Add:

   * Load Balancer
   * Cache
   * Database
5. Handle:

   * Failures
   * Bottlenecks
6. Discuss trade-offs

---

## 🧾 One-Line Summary

👉 **HLD = Designing scalable, reliable system architecture**

---
