
## Problèmes de connexion

**« Identifiants incorrects »**
- Vérifie que le verrouillage des majuscules est désactivé.
- Utilise **« Mot de passe oublié »** si nécessaire.
- Contacte un administrateur si le problème persiste.

**« Compte désactivé »**
Ton compte a été désactivé. Contacte un administrateur.

## Problèmes d'affichage

**Page blanche**
- Vide le cache du navigateur (Ctrl+F5).
- Vérifie que JavaScript est activé.
- Si le problème persiste, contacte l'administrateur.

**Le style ne s'affiche pas**
Problème serveur. Voir [Installation](Installation) section « Problèmes courants ».

## Problèmes de données

**Un véhicule n'apparaît pas dans la liste**
- Vérifie les filtres actifs.
- Vérifie que le véhicule n'est pas en statut **Hors service** (filtre par défaut).

**Le kilométrage est faux**
Modifie-le depuis la fiche du véhicule. Un avertissement s'affiche si la valeur
est inférieure à la précédente.

**La consommation semble incorrecte**
Vérifie que les kilométrages des pleins sont cohérents (croissants).
Modifier un kilométrage recalcule automatiquement les consommations suivantes.

## Problèmes d'alertes

**Je ne reçois pas les emails d'alerte**
- Vérifie que ton email est correct dans ton profil.
- Vérifie que les notifications sont activées dans les paramètres.
- Contacte l'administrateur pour vérifier la configuration SMTP.

## Problèmes d'export

**L'export PDF est vide**
- Vérifie que les filtres retournent des données.
- Réduis la période si le volume est trop important.

**L'export Excel est incomplet**
- Limite à **10 000 lignes** par export. Filtre par période plus courte.

## En cas de problème persistant

1. Note le message d'erreur exact.
2. Vérifie les logs (administrateur).
3. Contacte le support avec :
   - La description du problème
   - Les étapes pour le reproduire
   - Une capture d'écran si possible