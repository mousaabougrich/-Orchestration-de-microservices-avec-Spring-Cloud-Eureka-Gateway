# 🚗 Orchestration de Microservices avec Spring Cloud

Ce projet démontre l'implémentation d'une architecture microservices utilisant **Spring Cloud Eureka**, **Spring Cloud Gateway** et **OpenFeign** pour la communication inter-services.
![img.png](img.png)
![img_1.png](img_1.png)
## 📋 Table des matières

- [Architecture](#architecture)
- [Technologies utilisées](#technologies-utilisées)
- [Structure du projet](#structure-du-projet)
- [Services](#services)
- [Prérequis](#prérequis)
- [Installation et démarrage](#installation-et-démarrage)
- [Endpoints API](#endpoints-api)
- [Auteur](#auteur)

## 🏗️ Architecture

```
                                    ┌─────────────────┐
                                    │  Eureka Server  │
                                    │   (Port 8761)   │
                                    └────────┬────────┘
                                             │
                    ┌────────────────────────┼────────────────────────┐
                    │                        │                        │
            ┌───────▼───────┐       ┌────────▼────────┐      ┌───────▼───────┐
            │    Gateway    │       │  Service Client │      │Service Voiture│
            │  (Port 8888)  │       │   (Port 8088)   │      │  (Port 8089)  │
            └───────────────┘       └─────────────────┘      └───────────────┘
                    │                                                │
                    │                                                │
                    └────────────────────────────────────────────────┘
                                         OpenFeign
```

## 🛠️ Technologies utilisées

| Technologie | Version | Description |
|-------------|---------|-------------|
| **Spring Boot** | 3.1.5 | Framework principal |
| **Spring Cloud Netflix Eureka** | - | Service Discovery |
| **Spring Cloud Gateway** | - | API Gateway |
| **Spring Cloud OpenFeign** | - | Client HTTP déclaratif |
| **H2 Database** | - | Base de données en mémoire |
| **Java** | 17+ | Langage de programmation |
| **Maven** | - | Gestionnaire de dépendances |

## 📁 Structure du projet

```
├── pom.xml                    # POM parent (multi-module)
├── EurekaServer/              # Serveur de découverte Eureka
├── client/                    # Microservice de gestion des clients
├── service-voiture/           # Microservice de gestion des voitures
└── gateway/                   # API Gateway
```

## 🔧 Services

### 1. Eureka Server (Port 8761)

Serveur de découverte de services Netflix Eureka qui permet aux microservices de s'enregistrer et de se découvrir mutuellement.

**Configuration principale :**
```properties
spring.application.name=EurekaServer
server.port=8761
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false
```

### 2. Service Client (Port 8088)

Microservice gérant les informations des clients.

**Entité Client :**
| Champ | Type | Description |
|-------|------|-------------|
| id | Long | Identifiant unique |
| nom | String | Nom du client |
| age | Float | Âge du client |

**Données initiales :**
- Rabab SELIMANI (23 ans)
- Amal RAMI (22 ans)
- Samir SAFI (22 ans)

### 3. Service Voiture (Port 8089)

Microservice gérant les informations des voitures avec communication inter-service via OpenFeign.

**Entité Voiture :**
| Champ | Type | Description |
|-------|------|-------------|
| id | Long | Identifiant unique |
| marque | String | Marque du véhicule |
| matricule | String | Numéro d'immatriculation |
| model | String | Modèle du véhicule |
| clientId | Long | ID du client propriétaire |
| client | Client | Objet client (via OpenFeign) |

**Données initiales :**
- Toyota Corolla (A 25 333)
- Renault Megane (B 6 3456)
- Peugeot 301 (A 55 4444)

### 4. Gateway (Port 8888)

API Gateway qui route les requêtes vers les microservices appropriés.

**Routes configurées :**
| Route | Destination |
|-------|-------------|
| `/clients/**` | Service Client (8088) |
| `/client/**` | Service Client (8088) |

## ⚙️ Prérequis

- **Java 17** ou supérieur
- **Maven 3.6+**
- **IDE** (IntelliJ IDEA, Eclipse, VS Code)

## 🚀 Installation et démarrage

### 1. Cloner le projet

```bash
git clone <url-du-repository>
cd Orchestration-de-microservices-avec-Spring-Cloud-Eureka-Gateway-et-OpenFeign
```

### 2. Compiler le projet

```bash
mvn clean install
```

### 3. Démarrer les services (dans cet ordre ⚠️)

> **Important :** L'ordre de démarrage est crucial car les services dépendent les uns des autres.

**Étape 1 - Eureka Server :**
```bash
cd EurekaServer
mvn spring-boot:run
```
Attendre que le serveur soit complètement démarré (http://localhost:8761)

**Étape 2 - Service Client :**
```bash
cd client
mvn spring-boot:run
```
Vérifier l'enregistrement sur Eureka Dashboard

**Étape 3 - Service Voiture :**
```bash
cd service-voiture
mvn spring-boot:run
```

**Étape 4 - Gateway (optionnel) :**
```bash
cd gateway
mvn spring-boot:run
```

## 📡 Endpoints API

### Eureka Dashboard
| URL | Description |
|-----|-------------|
| `http://localhost:8761` | Dashboard Eureka |

### Service Client (Port 8088)
| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/clients` | Liste tous les clients |
| GET | `/client/{id}` | Récupère un client par ID |

### Service Voiture (Port 8089)
| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/voitures` | Liste toutes les voitures |
| GET | `/voitures/{id}` | Récupère une voiture par ID |
| GET | `/voitures/client/{id}` | Récupère les voitures d'un client |

### Via Gateway (Port 8888)
| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/clients` | Liste tous les clients (via Gateway) |
| GET | `/client/{id}` | Récupère un client par ID (via Gateway) |

## 🧪 Exemples de requêtes

### Récupérer tous les clients
```bash
curl http://localhost:8088/clients
```

### Récupérer un client par ID
```bash
curl http://localhost:8088/client/1
```

### Récupérer toutes les voitures
```bash
curl http://localhost:8089/voitures
```

### Récupérer une voiture avec les détails du client
```bash
curl http://localhost:8089/voitures/1
```

### Récupérer les voitures d'un client
```bash
curl http://localhost:8089/voitures/client/1
```

## 🔄 Communication Inter-Services

Le service voiture utilise **OpenFeign** pour communiquer avec le service client :

```java
@FeignClient(name = "SERVICE-CLIENT")
public interface ClientService {
    @GetMapping("/client/{id}")
    Client clientById(@PathVariable Long id);
}
```

Cette interface permet d'appeler le service client de manière déclarative, avec le load balancing géré automatiquement par Spring Cloud.

## 📊 Diagramme de séquence

```
Client HTTP          Gateway          Service Voiture       Service Client
     │                  │                    │                    │
     │  GET /voitures/1 │                    │                    │
     │─────────────────>│                    │                    │
     │                  │  GET /voitures/1   │                    │
     │                  │───────────────────>│                    │
     │                  │                    │  GET /client/{id}  │
     │                  │                    │───────────────────>│
     │                  │                    │    Client Data     │
     │                  │                    │<───────────────────│
     │                  │   Voiture + Client │                    │
     │                  │<───────────────────│                    │
     │  Response JSON   │                    │                    │
     │<─────────────────│                    │                    │
```

## 🐛 Dépannage

### Erreur : "Load balancer does not contain an instance for the service SERVICE-CLIENT"

**Cause :** Le service client n'est pas démarré ou n'est pas encore enregistré dans Eureka.

**Solution :**
1. Vérifier que Eureka Server est démarré
2. Vérifier que le service client est démarré
3. Attendre quelques secondes pour l'enregistrement
4. Vérifier sur http://localhost:8761 que SERVICE-CLIENT apparaît

### Erreur de connexion à Eureka

**Solution :** Vérifier que `eureka.client.service-url.defaultZone` est correctement configuré dans `application.properties`.

## 👤 Auteur

Projet réalisé dans le cadre d'un TP sur l'orchestration de microservices avec Spring Cloud.

## 📄 Licence

Ce projet est destiné à des fins éducatives.

---

⭐ Si ce projet vous a été utile, n'hésitez pas à lui donner une étoile !

