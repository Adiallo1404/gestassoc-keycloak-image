# gestassoc-keycloak-image

Custom Keycloak Docker image providing the pre-configured Identity and Access Management (IAM) layer for the Association Management Platform.

This image ships with a ready-to-use `gestassoc` realm, including roles, clients, and authentication settings required by the [frontend](https://github.com/Adiallo1404/gestion-associations-front) and [backend](https://github.com/Adiallo1404/GestionAssociations) applications.

## 🌐 Live Instance

| Service | URL |
|---|---|
| Keycloak (Identity Provider) | https://gestassoc-keycloak-v2.onrender.com |

## 🚀 Overview

Keycloak acts as the centralized Identity Provider (IdP) for the whole platform, handling authentication and authorization independently from the application layer, following the OAuth2 / OpenID Connect (OIDC) standard.

## 🏛️ Realm Configuration: `gestassoc`

### Clients

| Client ID | Type | Used by |
|---|---|---|
| `gestassoc-front` | Public (PKCE) | React frontend (browser-based SPA) |
| `gestassoc-api` | Confidential | Spring Boot backend (Resource Server) |

### Roles

- `USER`
- `ADMIN`
- `SUPER_ADMIN`

Roles are defined at the realm level and enforced by the backend through the `realm_access.roles` claim of the issued JWT.

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Identity Provider | Keycloak |
| Protocol | OpenID Connect / OAuth2 |
| Containerization | Docker |
| Deployment | Render |

## 🚀 Getting Started

### Prerequisites

- Docker

### Build the Image

​```bash
docker build -t gestassoc-keycloak .
​```

### Run the Container

​```bash
docker run -p 8080:8080 \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  gestassoc-keycloak
​```

Keycloak will be available at: http://localhost:8080

## 🔗 Related Resources

| Resource | Link |
|---|---|
| Frontend Repository | https://github.com/Adiallo1404/gestion-associations-front |
| Backend Repository | https://github.com/Adiallo1404/GestionAssociations |

## 👨‍💻 Author

Alassane Diallo
Focused on building secure, standards-based identity and access management for modern applications.
