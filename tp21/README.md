# TP21 - Microservices Spring Boot

Ce projet est une réécriture du TP21_WebClient, organisé dans le dossier `tp21`.

## Structure du projet

- `eureka-server` : Serveur Eureka pour la découverte de services.
- `service-car` : Microservice de gestion des voitures.
- `service-client` : Microservice de gestion des clients.

## Lancement rapide

1. Démarrer le serveur Eureka :
   ```bash
   cd eureka-server
   ./mvnw spring-boot:run
   ```
2. Démarrer les microservices :
   ```bash
   cd service-car
   ./mvnw spring-boot:run
   # puis dans un autre terminal
   cd service-client
   ./mvnw spring-boot:run
   ```

## Prérequis
- Java 17+
- Maven
- MySQL (pour les services car et client)

## Notes
- Les commentaires dans le code ont été adaptés pour plus de clarté.
- Chaque service possède son propre fichier `application.yaml` pour la configuration.

## Auteur
- Adapté par [Votre Nom] en 2026.
