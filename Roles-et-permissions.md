L'application utilise un système de rôles pour contrôler l'accès aux fonctionnalités.

##  Les rôles

| Rôle | Description |
|---|---|
| **Administrateur** | Accès complet à toutes les fonctionnalités |
| **Gestionnaire de parc** | Gestion des véhicules, conducteurs, entretiens et carburant |
| **Conducteur** | Consultation de son véhicule et saisie de ses pleins |
| **Lecteur** | Consultation seule (rapports, listes) |

##  Tableau des permissions

| Action | Admin | Gestionnaire | Conducteur | Lecteur |
|---|---|---|---|---|
| Voir les véhicules | oui | oui  | oui (le sien) | oui |
| Ajouter/modifier un véhicule | oui | oui | non | non |
| Supprimer un véhicule | oui | non | non | non |
| Voir les conducteurs | oui | oui | non | oui |
| Ajouter/modifier un conducteur | oui | oui | non | non |
| Planifier un entretien | oui | oui | non | non |
| Saisir un plein | oui | oui | oui (son véhicule) | non |
| Voir les rapports | oui | oui | non | oui |
| Gérer les utilisateurs | oui | non | non | non |
| Modifier les paramètres | oui | non | non | non |

##  Changer le rôle d'un utilisateur

1. Va dans **Paramètres → Utilisateurs**.
2. Clique sur l'utilisateur concerné.
3. Change son rôle dans la liste déroulante.
4. Enregistre.

 Seul un **Administrateur** peut changer les rôles.

##  Créer un utilisateur

1. Va dans **Paramètres → Utilisateurs**.
2. Clique sur **« Nouvel utilisateur »**.
3. Renseigne :
   - **Nom**, **Prénom**, **Email**
   - **Rôle**
4. Valide.

Un email d'invitation est envoyé pour définir le mot de passe.

##  Questions fréquentes

**Un utilisateur peut-il avoir plusieurs rôles ?**
Non, un seul rôle à la fois.

**Que se passe-t-il si je désactive un utilisateur ?**
Il ne peut plus se connecter, mais son historique est conservé.

**Peut-on créer un rôle personnalisé ?**
Pas dans la version actuelle. Les 4 rôles sont fixes.