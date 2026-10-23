# Architecture

Cette page décrit la structure de DrivePARC : les composants, leurs échanges et l'organisation du code. Les réglages cités proviennent de `config/settings.py`. Les points marqués **(à vérifier)** doivent être confirmés sur la branche `dev`.

## Vue d'ensemble

```
┌──────────────────────────────┐
│  Navigateur                  │
│  Application React (Vite)    │
└──────────────┬───────────────┘
               │ HTTP / JSON
               │ Authorization: Bearer <access_token>
               ▼
┌──────────────────────────────┐
│  API Django REST Framework   │
│  préfixe /api/v1/            │
│  JWT (SimpleJWT)             │
│  permissions + pagination    │
└──────────────┬───────────────┘
               │ ORM Django
               ▼
┌──────────────────────────────┐
│  Base de données             │
│  SQLite (par défaut)         │
│  MySQL ou PostgreSQL (option)│
└──────────────────────────────┘
```

Le frontend et le backend sont deux applications distinctes, reliées uniquement par l'API HTTP. Ils se lancent séparément en développement.

## Technologies

| Couche | Technologies |
|---|---|
| Backend | Python, Django, Django REST Framework, SimpleJWT |
| Documentation API | drf-yasg (Swagger et ReDoc) |
| Frontend | React, Vite, npm |
| Base de données | SQLite par défaut ; MySQL ou PostgreSQL sélectionnables par `DB_ENGINE`. Le pilote doit être installé séparément **(à vérifier dans `requirements.txt`)** |
| Tâches asynchrones | Celery, avec Redis comme broker, configurés dans `settings.py` **(à vérifier : tâches réellement utilisées)** |
| OCR | Tesseract, chemin configurable par `TESSERACT_CMD` **(à vérifier : usage réel)** |

## Configuration Django

Le fichier `config/settings.py` lit la plupart de ses valeurs dans les variables d'environnement via `python-decouple`.

| Réglage | Valeur par défaut | Variable |
|---|---|---|
| Clé secrète | `django-insecure-change-this-in-production` | `SECRET_KEY` |
| Mode debug | `True` | `DEBUG` |
| Hôtes autorisés | `localhost,127.0.0.1` | `ALLOWED_HOSTS` (liste séparée par des virgules) |
| Moteur de base | `sqlite` | `DB_ENGINE` (`sqlite`, `mysql`, `postgresql`) |
| Origines CORS | `http://localhost:3000,http://localhost:5173` | `CORS_ALLOWED_ORIGINS` |
| Durée du jeton d'accès | 60 minutes | `JWT_ACCESS_TOKEN_LIFETIME` |
| Durée du jeton de rafraîchissement | 1440 minutes | `JWT_REFRESH_TOKEN_LIFETIME` |
| Broker Celery | `redis://localhost:6379/0` | `REDIS_URL` |
| Chemin Tesseract | `/usr/bin/tesseract` | `TESSERACT_CMD` |

Fuseau horaire : `Africa/Douala`. Langue : `fr-fr`. Modèle utilisateur personnalisé : `users.User`.

## Applications Django

**Applications tierces** : `rest_framework`, `rest_framework_simplejwt`, `corsheaders`, `django_filters`, `drf_yasg`, `debug_toolbar`.

**Applications locales** : `apps.users`, `apps.vehicles`, `apps.reservations`, `apps.maintenance`, `apps.fuel`, `apps.expenses`, `apps.notifications`, `apps.reports`, `apps.documents`, et `core`.

Les commandes d'initialisation se trouvent dans `apps.users` et `apps.vehicles`, dans leur dossier `management/commands/`.

## Organisation du backend

Le backend est un projet Django (`backend/driveparc/`) composé de trois parties.

**`config/`** : configuration du projet.
- `settings.py` : réglages décrits ci-dessus.
- `urls.py` : routes racines, Swagger, ReDoc et administration.

**`core/`** : éléments partagés.
- `constants.py` : rôles et choix de statuts (véhicules, réservations, maintenances, pannes, dépenses, notifications).
- `permissions.py` : classes de permission métier.
- `pagination.py` : pagination commune, branchée comme pagination par défaut de DRF.
- `exceptions.py` : gestionnaire d'erreurs commun, branché dans `EXCEPTION_HANDLER` **(à vérifier : format des réponses d'erreur)**.
- `models.py` : `BaseModel`, dont héritent la plupart des modèles, avec `created_at`, `updated_at` et `is_active`.

**`apps/`** : une application Django par domaine métier.

| Application | Périmètre |
|---|---|
| `users` | Comptes, départements, registre du personnel, profils chauffeur et technicien |
| `vehicles` | Véhicules, affectations, assurances, documents véhicule |
| `reservations` | Demandes de réservation et validation |
| `maintenance` | Entretiens et pannes |
| `fuel` | Bons, transactions et allocations de carburant |
| `expenses` | Dépenses et budgets |
| `notifications` | Notifications des utilisateurs |
| `documents` | Documents rattachés aux véhicules |
| `reports` | Rapports de parc et de dépenses |

Chaque application suit en principe la même organisation : `models.py`, `serializers.py`, `views.py`, `urls.py`, et `management/commands/` si nécessaire.

### Routes racines

| Préfixe | Application |
|---|---|
| `/admin/` | Interface d'administration Django |
| `/api/docs/` | Swagger (drf-yasg) |
| `/api/redoc/` | ReDoc (drf-yasg) |
| `/api/v1/auth/` | `users` |
| `/api/v1/vehicles/` | `vehicles` |
| `/api/v1/reservations/` | `reservations` |
| `/api/v1/maintenance/` | `maintenance` |
| `/api/v1/fuel/` | `fuel` |
| `/api/v1/expenses/` | `expenses` |
| `/api/v1/notifications/` | `notifications` |
| `/api/v1/reports/` | `reports` |
| `/api/v1/documents/` | `documents` |

## Authentification et jetons

L'authentification repose sur SimpleJWT, avec les réglages suivants :

- Algorithme `HS256`, signé avec `SECRET_KEY`.
- En-tête `Authorization: Bearer <token>`.
- Rotation du jeton de rafraîchissement à chaque utilisation, et mise sur liste noire de l'ancien jeton après rotation.
- Mise à jour de `last_login` à chaque connexion.
- Identifiant de l'utilisateur placé dans la revendication `user_id`.

Flux :

1. L'utilisateur saisit ses identifiants dans l'interface React.
2. Le frontend appelle `POST /api/v1/auth/login/` et reçoit les jetons.
3. Il conserve les jetons et les informations du compte, notamment le rôle **(à vérifier : mécanisme de stockage dans `AuthContext.jsx`)**.
4. Chaque requête envoie le jeton d'accès.
5. À expiration, le frontend appelle `POST /api/v1/auth/refresh/` et remplace le jeton de rafraîchissement.

## Flux d'une requête

```
Composant React
  → appel API (fichier de src/api ou appel direct)
    → URL Django (config/urls.py puis apps/<domaine>/urls.py)
      → ViewSet ou APIView (apps/<domaine>/views.py)
        → authentification JWT
        → permissions de la vue
        → sérialiseur (apps/<domaine>/serializers.py)
        → modèle Django (apps/<domaine>/models.py)
      → réponse JSON (paginée pour les listes)
```

Côté DRF, les filtres par défaut sont `DjangoFilterBackend`, `SearchFilter` et `OrderingFilter`. Les listes sont paginées par défaut à 20 éléments (`PAGE_SIZE`).

## Organisation du frontend

Le frontend est une application React construite avec Vite (`frontend/`).

| Emplacement | Rôle |
|---|---|
| `src/main.jsx` | Point de montage de l'application **(à vérifier)** |
| `src/App.jsx` | Écran d'accueil, connexion et affichage du tableau de bord selon le rôle |
| `src/context/AuthContext.jsx` | État d'authentification partagé |
| `src/pages/dashboard/` | Tableaux de bord : gestionnaire, personnel, chauffeur |
| `src/api/` | Fichiers d'appel à l'API (authentification, véhicules, réservations, maintenance, carburant) |
| `src/routes/` | Routage et protection des routes **(à vérifier : utilisation effective dans `App.jsx`)** |

### Affichage selon le rôle

- `ADMIN` et `GESTIONNAIRE` : tableau de bord gestionnaire.
- `PERSONNEL` : tableau de bord personnel.
- `CHAUFFEUR` : tableau de bord chauffeur.
- `TECHNICIEN` : pas de tableau de bord dédié ; un écran « à venir » est affiché.

Une partie des appels passe par les fichiers de `src/api/`, et une partie est directement dans les tableaux de bord. Le détail est dans [Limites connues](Known-Limitations).

## Contrôle d'accès

Le contrôle d'accès repose sur trois niveaux :

1. **Authentification** : `IsAuthenticated` est la permission par défaut de DRF. Un endpoint qui ne déclare pas d'autre permission exige donc un JWT valide.
2. **Permissions de vue** : chaque vue peut déclarer ses propres classes. Plusieurs ne déclarent que `IsAuthenticated`.
3. **Permissions métier** : classes de `core/permissions.py`, à appliquer par rôle.

Dans l'état analysé, le troisième niveau n'est pas appliqué de façon systématique. Les contrôles par rôle doivent donc être vérifiés endpoint par endpoint.

## Journalisation

Les journaux sont écrits dans `logs/driveparc.log` et affichés dans la console. **Le dossier `logs/` doit exister avant le premier lancement**, sinon Django échoue au démarrage, car le gestionnaire de fichiers ne peut pas créer le fichier. **(à vérifier : présence du dossier dans le dépôt)**

## Environnements

| Aspect | Développement | Production |
|---|---|---|
| Base de données | SQLite | MySQL ou PostgreSQL via `DB_ENGINE` |
| `DEBUG` | `True` par défaut | Doit être `False` |
| Redirection HTTPS, cookies sécurisés, HSTS | Désactivés | Activés automatiquement si `DEBUG` est `False` |
| Email | Console | SMTP (`EMAIL_BACKEND` à configurer) |
| Documentation API | Accessible | À restreindre (voir ci-dessous) |

Les réglages suivants doivent être traités avant toute mise en production :

- **`SECRET_KEY`** : la valeur par défaut est une chaîne de développement. Elle sert aussi à signer les jetons JWT.
- **`DEBUG`** : la valeur par défaut est `True`. Un déploiement qui oublie la variable reste donc en mode debug.
- **`debug_toolbar`** : l'application et son middleware sont toujours chargés, même si ses routes ne sont ajoutées qu'en mode debug. Le paquet doit donc être présent dans l'environnement.
- **Documentation API** : Swagger et ReDoc sont publics (`AllowAny`).

## Voir aussi

- [Démarrage rapide](Getting-Started)
- [Référence API](API-Reference)
- [Modèle de données](Data-Model)
- [Limites connues](Known-Limitations)