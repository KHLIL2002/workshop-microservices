# Workshop 1 – Microservices

## 📌 Description

Ce projet a été réalisé dans le cadre du Workshop 1 – Applications Web Distribuées.

L'objectif est de développer des microservices indépendants en utilisant Spring Boot.

---

## 🏗️ Architecture

Le projet contient deux microservices :

### 🔹 Microservice Candidat
- Port : 8081
- Base de données : H2
- Fonctionnalités :
  - Afficher tous les candidats
  - Afficher candidat par id
  - Ajouter / Modifier / Supprimer candidat

### 🔹 Microservice Job
- Port : 8082
- Base de données : MySQL
- Fonctionnalités :
  - Afficher tous les jobs
  - Afficher job par id ou nom
  - Modifier l’état du poste (oui / non)

---

## 🛠️ Technologies utilisées

- Java
- Spring Boot
- Spring Data JPA
- H2 Database
- MySQL
- Maven

---

## 🚀 Lancement

Dans chaque microservice :

```bash
mvn spring-boot:run
