Expliqer l'hébergement de votre application. (Comment est-ce hébergé, quelles configuration, comment le mettre en place, ...)
Expliqer le déploiement de votre application.


# 1. Hébergement de l'application
L'application est hébergée sur une plateforme cloud qui permet de gérer les environnements backend et frontend séparément, tout en connectant les différents services requis (base de données, WebSocket, MQTT, etc.).

## Plateforme d'hébergement utilisée : Render

Render est une plateforme cloud qui offre un hébergement pour des services web, API, bases de données, et autres applications. Elle gère automatiquement les déploiements en continu via un dépôt Git, simplifiant les mises à jour.

# 2. Hébergement de l'application

* **Backend :**

       * Le backend (Node.js / Express) est configuré comme un Web Service sur Render.
       * Le serveur utilise des environnements dynamiques pour gérer le port (via process.env.PORT) afin de s'adapter à Render.
       * Une connexion MQTT est configurée pour interagir avec des dispositifs IoT.

* **Frontend :**

       * Le frontend (React) est hébergé comme une application statique via la commande de build (npm run build) qui génère les fichiers prêts pour le déploiement.
       * Les fichiers sont servis via le CDN intégré de Render.


* **Base de données :**

* L'application utilise MongoDB Atlas pour stocker les données. MongoDB Atlas est une solution cloud pour MongoDB qui offre des clusters faciles à configurer.