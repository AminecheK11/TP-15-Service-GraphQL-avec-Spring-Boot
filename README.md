# TP 15 : Service GraphQL avec Spring Boot

**Réalisé par :** Amine Chekkouri

## 1. Configuration initiale (Spring Initializr)

Le projet a été généré via l'outil Spring Initializr avec les paramètres suivants :
- **Projet** : Maven
- **Langage** : Java
- **Version Spring Boot** : 4.1.3
- **Groupe** : ma.projet
- **Artefact** : graph
- **Java** : 17

**Dépendances ajoutées :**
- Spring for GraphQL
- Spring Web
- Spring Data JPA
- H2 Database
- Lombok

**Capture d'écran de la configuration Spring Initializr :**

<img width="1837" height="1036" alt="cap2" src="https://github.com/user-attachments/assets/221d62d3-0798-4c21-bce6-7e7a09904698" />




---

## 2. Vérification et Compilation du projet

Une fois le code implémenté, le projet a été compilé et testé avec succès en utilisant la commande Maven `mvn -B test`. Le résultat affiche un `BUILD SUCCESS` avec 0 erreur.

**Capture d'écran du résultat des tests :**

<img width="842" height="266" alt="cap1" src="https://github.com/user-attachments/assets/e6b53a4b-087d-4ff0-adef-8a79129f8c81" />




---

## 3. Description du projet

Ce projet implémente une API GraphQL pour la gestion de comptes bancaires. Il permet de :
- Créer et sauvegarder des comptes (via une Mutation).
- Lister tous les comptes ou en rechercher un spécifique par son ID (via des Queries).
- Obtenir des statistiques globales sur les soldes (nombre de comptes, somme totale, moyenne).

L'application utilise une base de données H2 en mémoire et est accessible via l'interface GraphiQL à l'adresse `http://localhost:8082/graphiql`.
