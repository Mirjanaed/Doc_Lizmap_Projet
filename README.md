#  Projet Lizmap Web Client - Documentation d'Installation

Ce dépôt regroupe la documentation et la configuration pour l'installation de Lizmap sur un **MacBook Air (Intel i5)** sous **macOS Monterey (12.7.6)**.

> **Note :** L'installation via Docker ayant été abandonnée pour cause d'incompatibilité logicielle avec Monterey, ce projet utilise une architecture native basée sur **MAMP** et **PostgreSQL**.

---

##  Environnement Technique
* **OS :** macOS 12.7.6 (Monterey)
* **Serveur Web :** MAMP (Version Gratuite)
* **Langage :** PHP 8.4.17 (configuré via MAMP)
* **Base de Données :** PostgreSQL + PostGIS (via Postgres.app)
* **Gestionnaire de dépendances :** Composer

---

##  Étapes de Configuration Réalisées

### 1. Base de Données (PostgreSQL/PostGIS)
La base de données a été initialisée pour supporter les données spatiales de QGIS :
```sql
CREATE DATABASE lizmap_db;
-- Connexion à la base puis :
CREATE EXTENSION postgis;

---
