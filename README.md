
<div align="center">

# 🔐 POTTAL AI — Identity & Access Management

### Secure Identity. Centralized Authentication. Controlled Access.

**Custom Keycloak Docker Image**

![Keycloak](https://img.shields.io/badge/Keycloak-Identity%20Provider-4D4D4D?style=for-the-badge&logo=keycloak)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-Security-EB5424?style=for-the-badge)
![OpenID Connect](https://img.shields.io/badge/OpenID_Connect-Authentication-F78C40?style=for-the-badge)
![Render](https://img.shields.io/badge/Render-Cloud-000000?style=for-the-badge&logo=render)
![Production](https://img.shields.io/badge/Status-Production-success?style=for-the-badge)

[Live Application](https://pottalai.vercel.app) •
[Backend](https://github.com/Adiallo1404/GestionAssociations) •
[Frontend](https://github.com/Adiallo1404/gestion-associations-front)

</div>

---

## 🌍 About POTTAL AI

**POTTAL AI** is an AI-powered association management platform designed to help associations and non-profit organizations manage their members, contributions, payments, projects, governance and financial operations.

This repository provides the centralized **Identity and Access Management (IAM)** infrastructure of the platform through a custom Keycloak Docker image.

It ensures secure authentication, identity management and role-based access control across the application ecosystem.

---

## 🌐 Production Environment

| Service | Deployment |
|---|---|
| POTTAL AI Application | [Live Application](https://pottalai.vercel.app) |
| Backend REST API | [Render](https://gestionassociations.onrender.com) |
| Identity Provider | [Keycloak](https://gestassoc-keycloak-v2.onrender.com) |
| API Documentation | [Swagger UI](https://gestionassociations.onrender.com/swagger-ui/index.html) |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U["Users"]
    F["React / TypeScript Frontend"]
    K["Keycloak Identity Provider"]
    B["Spring Boot REST API"]
    D[("PostgreSQL / Neon")]
    A["Spring AI Agent"]
    G["Groq LLM Provider"]

    U --> F
    F <-->|OIDC / PKCE| K
    F -->|Bearer JWT| B
    B -->|JWT Validation / Admin API| K
    B --> D
    B --> A
    A --> G

    style K fill:#5636A5,color:#fff
    style F fill:#087EA4,color:#fff
    style B fill:#6DB33F,color:#fff
    style A fill:#5636A5,color:#fff
    style D fill:#336791,color:#fff
```

Keycloak acts as the centralized identity provider, independently of the frontend, business logic and artificial intelligence components.

---

## ✨ Key Features

- Centralized Identity and Access Management (IAM)
- OAuth2 and OpenID Connect authentication
- Authorization Code Flow with PKCE
- JWT-based authentication
- Role-Based Access Control (RBAC)
- Realm and client configuration
- Keycloak Admin API integration
- Separation of public and confidential clients
- Docker-based deployment
- Cloud hosting on Render
- Integration with the POTTAL AI ecosystem

---

## 🏛️ Realm Configuration

**Realm:** `gestassoc`

### Application Clients

| Client ID | Client Type | Responsibility |
|---|---|---|
| `gestassoc-front` | Public | React SPA authentication with PKCE |
| `gestassoc-api` | Confidential | Backend identity administration |

The Spring Boot backend independently validates access tokens as an OAuth2 Resource Server.

### Global Roles

| Role | Responsibility |
|---|---|
| `SUPER_ADMIN` | Platform-wide administration |
| `ADMIN` | Authorized association administration |
| `USER` | Association member access |

### Association-Level Authorization

Keycloak manages global identity and realm roles.

The Spring Boot backend additionally enforces association membership, resource ownership and business-specific permissions.

This separation prevents global authentication from automatically granting unrestricted access to association data.

---

## 🤖 AI Security Integration

The identity infrastructure supports secure access to the POTTAL AI assistant.

The backend enforces:

- Authenticated AI conversations
- Association-level access control
- Permission-based AI tool execution
- User-specific conversation history
- Restricted access to financial and administrative information
- Confirmation workflows for sensitive actions

AI capabilities are governed by backend authorization rules rather than relying solely on instructions sent to the language model.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Keycloak | Identity and Access Management |
| OAuth2 | Authorization framework |
| OpenID Connect | Authentication protocol |
| JWT | Access token representation |
| RBAC | Role-based authorization |
| Docker | Containerization |
| Render | Cloud deployment |
| Spring Security | Backend token validation |
| keycloak-js | Frontend authentication integration |

---

## 🚀 Getting Started

### Prerequisites

- Docker
- Git

### Clone the Repository

```bash
git clone https://github.com/Adiallo1404/gestassoc-keycloak-image.git
cd gestassoc-keycloak-image
```

### Build the Docker Image

```bash
docker build -t gestassoc-keycloak .
```

### Run Locally

For images using the legacy Keycloak administrator environment variables:

```bash
docker run --name gestassoc-keycloak -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=your_local_password \
  gestassoc-keycloak
```

For newer Keycloak versions, use `KC_BOOTSTRAP_ADMIN_USERNAME` and `KC_BOOTSTRAP_ADMIN_PASSWORD` instead.

Local instance:

http://localhost:8080

---

## 🔒 Security Practices

- Never commit credentials or client secrets.
- Use environment variables for sensitive configuration.
- Restrict redirect URIs to authorized application domains.
- Configure trusted web origins explicitly.
- Use HTTPS in production.
- Apply least-privilege authorization.
- Keep Keycloak and container dependencies updated.
- Separate development and production environments.

---

## ☁️ Deployment Architecture

| Component | Hosting |
|---|---|
| React Frontend | Vercel |
| Spring Boot Backend | Render |
| Keycloak Identity Provider | Render |
| PostgreSQL Database | Neon |
| AI Inference | Groq |

---

## 📂 POTTAL AI Ecosystem

| Repository | Description |
|---|---|
| [GestionAssociations](https://github.com/Adiallo1404/GestionAssociations) | Spring Boot REST API, AI agent and business services |
| [gestion-associations-front](https://github.com/Adiallo1404/gestion-associations-front) | React and TypeScript frontend |
| [gestassoc-keycloak-image](https://github.com/Adiallo1404/gestassoc-keycloak-image) | Identity and security infrastructure |

---

## 🗺️ Roadmap

### Implemented

- [x] Centralized identity management
- [x] OAuth2 / OpenID Connect integration
- [x] JWT authentication
- [x] Realm-based roles
- [x] Association-level authorization integration
- [x] AI assistant authentication integration
- [x] Docker containerization
- [x] Production deployment

### Future Enhancements

- [ ] Multi-Factor Authentication (MFA)
- [ ] Automated security testing
- [ ] Advanced identity monitoring
- [ ] Authentication audit dashboards
- [ ] Automated realm configuration deployment
- [ ] High-availability infrastructure

---

## 👨‍💻 Author

<div align="center">

### Alassane Diallo

**Full Stack Software Developer**

Java • Spring Boot • React • Angular • React Native

AI Integration • Application Security • Microservices • Cloud

[![GitHub](https://img.shields.io/badge/GitHub-Adiallo1404-181717?style=for-the-badge&logo=github)](https://github.com/Adiallo1404)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Alassane_Diallo-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/alassane-diallo-dev)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alassanediallozig@gmail.com)

**Open to full-time software engineering opportunities (CDI).**

---

*POTTAL AI — Intelligence at the service of communities.*

</div>
