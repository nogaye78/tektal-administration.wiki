# Partie Admin – Tektal

## Présentation

La partie **Admin** de Tektal permet à l’équipe de gérer la plateforme et les contenus créés par les utilisateurs ou établissements.  

### Objectifs principaux
- Superviser tous les chemins créés.  
- Gérer les utilisateurs et les établissements.  
- Approuver, masquer ou supprimer des chemins.  
- Mettre en avant des chemins officiels.  

___________________________________****___________________________________

## Fonctionnalités

### Dashboard Admin
- Vue d’ensemble :
  - Nombre total de chemins créés.
  - Nombre d’utilisateurs actifs.
  - Nombre d’établissements enregistrés.
- Statistiques par statut de chemin :
  - Approuvés (`published`)
  - En attente (`draft`)
  - Masqués (`hidden`)

### Gestion des chemins
- Filtrer les chemins par statut ou type.
- Approuver un chemin pour le rendre visible à tous.
- Masquer ou supprimer un chemin inapproprié.
- Marquer un chemin comme “officiel” pour un établissement.

### Gestion des utilisateurs
- Voir la liste de tous les utilisateurs.
- Identifier les établissements.
- Vérifier l’activité et le rôle de chaque utilisateur.

### Navigation logique
- L’Admin se connecte → voit le **Dashboard global**.
- Chaque statistique est calculée automatiquement depuis la base de données.
- Les actions sur les chemins impactent directement le Feed visible par les utilisateurs.

________________________________________****________________________________________

## Logique simplifiée du Dashboard

1. **Statistiques globales**
   - `Total Chemins` = nombre total de chemins créés.
   - `Approuvés` = chemins publiés.
   - `En attente` = chemins en brouillon.
   - `Masqués` = chemins supprimés ou masqués.

2. **Vue par rôle**
   - **Admin** : voit tous les chemins et tous les utilisateurs.
   - **Etablissement** : voit uniquement ses propres chemins et stats.

3. **Actions sur les chemins**
   - **Approuver** → chemin visible sur le Feed.
   - **Masquer / Supprimer** → chemin n’apparaît plus sur le Feed.
   - **Badge officiel** → met en avant le chemin dans le Feed.

______________________________________****______________________________________

## Améliorations futures
- Recherche et filtre rapide pour chemins ou utilisateurs.
- Historique des modifications (logs).
- Notifications internes pour chemins en attente ou problèmes détectés.