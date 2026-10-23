#  Module Carburant

Ce module permet de saisir les pleins de carburant et de suivre la consommation des véhicules.

##  Liste des pleins

| Colonne | Description |
|---|---|
| Date | Date du plein |
| Véhicule | Immatriculation |
| Conducteur | Conducteur au moment du plein |
| Litres | Quantité de carburant |
| Prix total | Montant en Fcfa |
| Kilométrage | Km au compteur |
| Consommation | Calculée automatiquement (L/100 km) |

##  Saisir un plein

1. Clique sur **« Nouveau plein »**.
2. Remplis le formulaire :
   - **Véhicule** (obligatoire)
   - **Date** (par défaut : aujourd'hui)
   - **Litres** (obligatoire)
   - **Prix total** (obligatoire)
   - **Kilométrage** (obligatoire)
   - **Conducteur** (optionnel, pré-rempli si le véhicule est affecté)
3. Enregistre.

##  Calcul de la consommation

La consommation est calculée entre **deux pleins consécutifs** du même véhicule :