# celestial-bodies-database


Ce projet a été réalisé dans le cadre du curriculum **Relational Database** de freeCodeCamp.  
L’objectif était de construire une base de données PostgreSQL complète représentant un univers fictif composé de galaxies, étoiles, planètes et lunes.

Le projet se déroule dans une machine virtuelle fournie par freeCodeCamp et doit respecter une série de contraintes techniques (clés primaires, clés étrangères, types de données, contraintes NOT NULL, UNIQUE, etc.).

---

##  Contenu du dépôt

- **universe.sql**  
  Ce fichier contient l’intégralité de la base de données :  
  - création de la base `universe`  
  - création des tables (`galaxy`, `star`, `planet`, `moon`, `planet_types`)  
  - insertion des données  
  - contraintes et relations entre les tables  

Ce fichier a été généré avec la commande :

```bash
pg_dump -cC --inserts -U freecodecamp universe > universe.sql
```

---

##  Technologies utilisées

- **PostgreSQL 12**
- **psql** (client PostgreSQL)
- **freeCodeCamp Relational Database VM**
- **GitHub Codespaces**

---

##  Objectifs du projet

Le projet devait respecter les exigences suivantes :

- Créer une base de données nommée **universe**
- Créer au moins **5 tables**
- Chaque table doit avoir :
  - une clé primaire auto-incrémentée
  - une colonne `name` de type `VARCHAR`
  - au moins 5 colonnes pour `galaxy`, `star`, `planet`, `moon`
  - au moins 3 lignes
  - au moins 2 colonnes `NOT NULL`
  - au moins 1 colonne `UNIQUE`
- Utiliser les types :
  - `INT`
  - `NUMERIC`
  - `TEXT`
  - `BOOLEAN`
- Respecter les relations :
  - `star.galaxy_id` → `galaxy.galaxy_id`
  - `planet.star_id` → `star.star_id`
  - `moon.planet_id` → `planet.planet_id`
- Insérer :
  - 6 galaxies
  - 6 stars
  - 12 planets
  - 20 moons

---

##  Comment utiliser le fichier

Pour recréer la base de données :

```bash
psql -U postgres < universe.sql
```

Cela reconstruira automatiquement :

- la base `universe`
- toutes les tables
- toutes les données

---
