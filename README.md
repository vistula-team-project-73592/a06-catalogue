# A06 Catalogue – Distributed Product Catalogue Microservices

A two-person Spring Boot microservice project developed for the **Team Project IT** course at Vistula University. Each service manages its own product catalogue with persistent PostgreSQL storage and fetches products in real time from the partner's service via REST API.

## Live Deployments & Repositories
- **Matin Valiyev:**
  - **Live App:** https://matin-catalogue.onrender.com
  - **GitHub Repository:** https://github.com/metin73991/a06-catalogue
- **Subhan Farajli:**
  - **Live App:** https://subhan-catalogue.onrender.com
  - **GitHub Repository:** https://github.com/vistula-team-project-73592/a06-catalogue

## Architecture Overview
Both services are independent Spring Boot 4.2.0 (Java 21) applications containerized with Docker and deployed on Render with separate PostgreSQL databases.

```text
[Matin's App]  <-- RestClient (PARTNER_API_URL) -->  [Subhan's App]
     |                                                     |
[PostgreSQL DB]                                     [PostgreSQL DB]
