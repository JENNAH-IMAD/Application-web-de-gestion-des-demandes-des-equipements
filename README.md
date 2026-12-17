<div align="center">

# MunisysEquip

**Application web de gestion des demandes d’équipement informatique, avec validation hiérarchique des demandes**

Projet de fin d’études réalisé lors d’un stage chez Munisys (2024).

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-2019%2B-CC2927?logo=microsoftsqlserver&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Ant Design](https://img.shields.io/badge/Ant_Design-5-0170FE?logo=antdesign&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)

<br>

<img src="docs/screenshots/connexion.jpg" alt="Page de connexion MunisysEquip" width="100%">

</div>

---

## Sommaire

- [Présentation](#présentation)
- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Stack technique](#stack-technique)
- [Architecture](#architecture)
- [Installation et lancement](#installation-et-lancement)
- [API REST](#api-rest)
- [Structure du projet](#structure-du-projet)
- [État du projet](#état-du-projet)
- [Contributeurs](#contributeurs)

---

## Présentation

**MunisysEquip** permet aux collaborateurs de consulter leur matériel informatique et de demander un nouvel équipement. Chaque demande suit la chaîne hiérarchique du service (ingénieur, chef d’équipe, chef de service, manager), qui la valide ou la refuse.

Le rapport complet du projet est disponible dans le dépôt : [Rapport de projet de fin d’études (PDF)](Rapport%20de%20projet%20fin%20d'%C3%A9tude%20IMAD%20JENNAH.pdf).

---

## Aperçu

Captures prises sur une instance locale (Spring Boot, SQL Server et Vite) avec des données de démonstration.

| Tableau de bord | Mon inventaire |
| :---: | :---: |
| <img src="docs/screenshots/tableau-de-bord.jpg" alt="Tableau de bord" width="100%"> | <img src="docs/screenshots/mon-inventaire.jpg" alt="Inventaire de l’employé" width="100%"> |
| **Nouvelle demande** | **Mon historique** |
| <img src="docs/screenshots/nouvelle-demande.jpg" alt="Formulaire de demande de matériel" width="100%"> | <img src="docs/screenshots/mon-historique.jpg" alt="Historique des demandes" width="100%"> |
| **Demandes à traiter (superviseur)** | **Membres encadrés (superviseur)** |
| <img src="docs/screenshots/demandes-a-traiter.jpg" alt="Demandes des membres" width="100%"> | <img src="docs/screenshots/membres-encadres.jpg" alt="Membres encadrés" width="100%"> |
| **Gestion des approbations (admin)** | **Gestion des permissions (admin)** |
| <img src="docs/screenshots/gestion-approbations.jpg" alt="Chaîne d’approbation par service" width="100%"> | <img src="docs/screenshots/gestion-permissions.jpg" alt="Superviseurs et rôles par service" width="100%"> |

---

## Fonctionnalités

### Employé

- Connexion sécurisée par **JWT**.
- **Mon inventaire** : liste du matériel attribué (nom, type, numéro de série, statut, date de réception) avec recherche.
- **Nouvelle demande** : catégorie de matériel et description du besoin.
- **Mon historique** : suivi des demandes et de leur statut.

### Superviseur

- **Membres encadrés** : collaborateurs rattachés, avec accès à leur inventaire et à leurs demandes.
- **Demandes à traiter** : consultation, validation ou refus des demandes.

### Administrateur

- **Gestion des permissions** : superviseurs de chaque service par niveau et modification des rôles des employés.
- **Gestion des approbations** : configuration de la chaîne de validation de chaque employé.

### Hiérarchie de validation

Les grades sont `TECHNICIAN`, `ENGINEER`, `TEAM_LEADER`, `SERVICE_LEADER`, `MANAGER` et `DIRECTOR`. Au démarrage, le backend désigne automatiquement un superviseur par grade pour chaque service complet (manager, chef de service, chef d’équipe et ingénieur), puis calcule les superviseurs de chaque employé par niveau.

```mermaid
flowchart LR
    T[Technicien] -->|niveau 1| E[Ingénieur]
    E -->|niveau 2| TL[Chef d’équipe]
    TL -->|niveau 3| SL[Chef de service]
    SL -->|niveau 4| M[Manager]
```

---

## Stack technique

| Couche | Outils |
| --- | --- |
| Backend | Java 17, Spring Boot 3.3, Spring Web, Spring Data JPA, Spring Security, Validation, Actuator, jjwt 0.11.5, ModelMapper, Lombok, Maven |
| Base de données | Microsoft SQL Server |
| Frontend | React 18, Vite 5, Ant Design 5, Material UI, React Router 6, Axios, Chart.js, Recharts, Day.js |

---

## Architecture

```mermaid
flowchart LR
    U[Navigateur] --> F["Frontend React<br>Vite · port 5173"]
    F -->|"REST + JWT<br>http://localhost:8081/api"| B["Backend Spring Boot<br>port 8081"]
    B -->|JPA / Hibernate| D[("SQL Server<br>base test1")]
```

---

## Installation et lancement

### Prérequis

- Java 17 et Maven (ou le wrapper `mvnw` fourni)
- Node.js 18 ou plus récent
- Microsoft SQL Server (local ou conteneur Docker)

### 1. Base de données

Créez la base et un compte SQL Server, par exemple avec Docker :

```bash
docker run -d --name mssql -e ACCEPT_EULA=Y -e 'MSSQL_SA_PASSWORD=VotreMotDePasse1!' \
  -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
```

```sql
CREATE DATABASE test1;
```

Renseignez ensuite la connexion dans `backend/src/main/resources/application.properties` :

```properties
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=test1;encrypt=false;
spring.datasource.username=votre_utilisateur
spring.datasource.password=votre_mot_de_passe
spring.jpa.hibernate.ddl-auto=update
server.port=8081
```

### 2. Backend

```bash
git clone https://github.com/JENNAH-IMAD/Application-web-de-gestion-des-demandes-des-equipements.git
cd Application-web-de-gestion-des-demandes-des-equipements/backend
./mvnw spring-boot:run        # Windows : mvnw.cmd spring-boot:run
```

L’API démarre sur **http://localhost:8081** et Hibernate crée les tables.

### 3. Données de départ

L’inscription exige que les rôles et les services existent :

```sql
USE test1;
INSERT INTO roles (name) VALUES ('ROLE_ADMIN'), ('ROLE_ADMIN_SUPERVISOR'), ('ROLE_SUPERVISOR');
INSERT INTO services (name) VALUES ('Informatique'), ('Finance');
```

Créez ensuite les comptes avec l’API (le grade doit être l’une des valeurs listées plus haut) :

```bash
curl -X POST http://localhost:8081/api/auth/register -H "Content-Type: application/json" \
  -d '{"name":"Nadia Alaoui","username":"nalaoui","password":"MotDePasse1!","grad":"ENGINEER","service":"Informatique"}'
```

Redémarrez le backend une fois qu’un service compte un manager, un chef de service, un chef d’équipe et un ingénieur : les superviseurs sont alors attribués automatiquement. Pour donner le rôle administrateur à un compte :

```sql
UPDATE users_roles SET role_id = (SELECT id FROM roles WHERE name = 'ROLE_ADMIN')
WHERE user_id = (SELECT id FROM users WHERE username = 'admin');
```

### 4. Frontend

```bash
cd ../frontend
npm install
npm run dev
```

L’application est disponible sur **http://localhost:5173**.

---

## API REST

Toutes les routes sauf `/api/auth/**` attendent l’en-tête `Authorization: Bearer <token>`.

| Méthode | Route | Rôle |
| --- | --- | --- |
| POST | `/api/auth/register` | Créer un compte |
| POST | `/api/auth/login` | Se connecter (`username`, `password`) et recevoir un JWT |
| GET | `/api/inventory/user` | Inventaire de l’utilisateur connecté |
| POST | `/api/inventory/user/{userId}/equipment` | Ajouter du matériel à un utilisateur |
| GET | `/api/inventory/service/{serviceId}` | Inventaire d’un service |
| POST / GET | `/api/requests/current-user` | Créer ou lister ses demandes |
| GET | `/api/requests/service/{serviceId}` | Demandes d’un service |
| PUT | `/api/requests/{requestId}/status` | Changer le statut d’une demande |
| GET | `/api/supervisors/service/{serviceId}/supervisors` | Superviseurs d’un service |
| GET | `/api/user-supervisors/{userId}` | Superviseurs d’un employé |
| GET / POST / PUT / DELETE | `/api/users` | Gestion des utilisateurs (admin) |
| PUT | `/api/users/{id}/role` | Modifier le rôle d’un utilisateur |

---

## Structure du projet

```text
.
├── backend/                         # API Spring Boot
│   └── src/main/java/com/example/MunisysEquip/
│       ├── config/                  # Spring Security
│       ├── controller/              # Auth, inventaire, demandes, superviseurs, utilisateurs
│       ├── dto/                     # Objets d’échange
│       ├── entity/                  # User, Equipment, Request, ServiceEntity, superviseurs
│       ├── repository/              # Spring Data JPA
│       ├── security/                # Filtre et fournisseur JWT
│       └── service/                 # Logique métier et attribution des superviseurs
├── frontend/                        # Application React
│   └── src/
│       ├── components/common/       # Inventaire, demandes, historique, menu
│       ├── components/supervisor/   # Membres et demandes à traiter
│       ├── components/admin/        # Approbations et permissions
│       └── services/                # Appels Axios vers l’API
├── docs/screenshots/                # Captures du README
└── Rapport de projet fin d'étude IMAD JENNAH.pdf
```

---

## État du projet

Le projet était en développement actif à la fin du stage. L’inventaire, la création de demandes, l’historique et la gestion des permissions utilisent l’API. Le tableau de bord, les demandes à traiter et la gestion des approbations affichent encore des données d’exemple écrites dans le frontend.

Le dépôt [GDE-V1](https://github.com/JENNAH-IMAD/GDE-V1) contient une première version du backend.

---

## Contributeurs

- **Imad Jennah** · [GitHub](https://github.com/JENNAH-IMAD) · [LinkedIn](https://www.linkedin.com/in/imad-jennah/)
- **Ahmed Bassou**
- **Alioune Lesse Diop**
