
Cette page décrit l'architecture de l'application de gestion de parc automobile :
stack technique, organisation du code, base de données et flux principaux.

##  Stack technique

| Couche | Technologie |
|---|---|
| **Backend** | PHP 8.1+ / Laravel 10 |
| **Base de données** | MySQL 8.0+ |
| **Frontend** | Blade + Tailwind CSS + Alpine.js |
| **Authentification** | Laravel Breeze (sessions) |
| **File d'attente** | Laravel Queue (base de données) |
| **Emails** | SMTP (configurable) |
| **Serveur web** | Nginx ou Apache |

 L'application est **monolithique** : un seul dépôt, un seul déploiement.
Pas de microservices, pas d'API séparée (pour l'instant).

##  Structure des dossiers