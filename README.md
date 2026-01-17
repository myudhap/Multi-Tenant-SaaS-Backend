<p align="center">
  <a href="" rel="noopener">
 <img width=380px height=250px src="https://res.cloudinary.com/dicnepxiv/image/upload/v1768630537/hdh287ey2h.png" alt="Project logo"></a>
</p>

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![GitHub Issues](https://img.shields.io/github/issues/kylelobo/The-Documentation-Compendium.svg)](https://github.com/kylelobo/The-Documentation-Compendium/issues)
[![GitHub Pull Requests](https://img.shields.io/github/issues-pr/kylelobo/The-Documentation-Compendium.svg)](https://github.com/kylelobo/The-Documentation-Compendium/pulls)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](/LICENSE)

</div>

---

## 📝 Table of Contents

- [Overview](#overview)
- [Key Features](#key_features)
- [Authentication & Authorization](#authentication)
- [Roles & Permissions](#roles)
- [Tech Stack](#tech)
- [Authors](#authors)

---

## 📌 Overview <a name = "overview"></a>

This project is a backend service for a multi-tenant SaaS application, where a single backend instance serves multiple organizations (tenants) while ensuring strict data isolation and secure access control.

The primary goal of this project is to demonstrate real-world backend engineering practices, including authentication, authorization, tenant scoping, audit logging, and system scalability considerations.

<br>

---

## 🎯 Key Features <a name = "key_features"></a>

- Multi-tenant architecture (single database, shared schema)
- Tenant-aware authentication & authorization
- Role-Based Access Control (RBAC)
- Secure JWT authentication with refresh token rotation
- Per-tenant rate limiting
- Audit logging for critical actions
- Soft delete & data retention strategy
- Background job processing
- OpenAPI / Swagger documentation
- Production-ready Fastify plugin architecture

<br>

---

## 🔐 Authentication & Authorization <a name = "authentication"></a>

### Authentication

- JWT-based authentication
- Access token + refresh token
- Refresh token rotation
- Token invalidation on logout

### Authorization

- Role-Based Access Control (RBAC)
- Permissions are enforced at endpoint level
- Fine-grained permission checks (e.g. ```project:create```, ```user:invite```)

<br>

---

## 🧑‍⚖️ Roles & Permissions <a name = "roles"></a>

| Role  | Description |
| ---  | --- |
| Owner | Full control over tenant |
| Admin | Manage users and resources |
| Member | Access assigned resources |
| Viewer | Read-only access |

<br>

---

## 🧰 Tech Stack <a name = "tech"></a>

- Runtime: Node.js
- Framework: Fastify
- Database: PostgreSQL
- Cache: Redis
- ORM / Query Builder: (Prisma / Drizzle / Knex)
- Authentication: JWT
- Documentation: OpenAPI (Swagger)
- Containerization: Docker

<br>

---

## 🧑‍💻 Author <a name = "author"></a>

## Muhammad Yudha Prastya
- Backend Engineer
- [@myudhap](https://github.com/myudhap) - Idea & Initial work
