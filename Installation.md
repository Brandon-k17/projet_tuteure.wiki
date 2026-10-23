# Démarrage rapide

## Prérequis

- Python 3 (version à préciser selon `backend/driveparc/requirements.txt`) **(à vérifier)**
- Node.js et npm
- Git

Aucun serveur de base de données externe n'est nécessaire : le projet utilise SQLite par défaut.

## Backend (Windows, PowerShell)

```powershell
cd backend\driveparc
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

L'API répond alors sur `http://localhost:8000/`. Les routes sont préfixées par `/api/v1/`.

## Frontend

Dans un second terminal :

```powershell
cd frontend
npm ci
npm run dev
```

## Données de démonstration

Des commandes d'initialisation existent (`init_driveparc`, `init_vehicles`) et des données de test sont dans `database/seeds.py`. Elles contiennent des identifiants de démonstration : ne les utilisez pas en production et ne les recopiez pas dans la documentation publique.

## Documentation de l'API

- Swagger : `/api/docs/`
- ReDoc : `/api/redoc/`

## Autres systèmes

- macOS et Linux : les commandes d'activation du venv diffèrent (`source .venv/bin/activate`). **(à tester)**
- Le fichier `.env.example` liste les variables d'environnement disponibles. Copiez-le en `.env` si nécessaire.