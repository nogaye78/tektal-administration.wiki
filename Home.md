# TEKTAL
## WIKI — Guide Administrateur
### Panel de contrôle · Actions et procédures
Version 1.0.0 · Avril 2026

---

# 1. Présentation du panel admin

Le panel d'administration Tektal est une interface web accessible uniquement aux administrateurs et aux établissements autorisés. Il permet de gérer l'ensemble des chemins, des utilisateurs et des établissements enregistrés sur la plateforme.

**URL d'accès :**  
https://tektal-administration.vercel.app

## 1.1 Rôles disponibles

| Rôle | Accès | Description |
|------|------|------------|
| Super Admin | Panel complet | Compte principal créé en dur. Impossible à supprimer ou modifier |
| Admin | Panel complet | Gère les chemins, utilisateurs et établissements |
| Établissement | Mes Chemins | Accès limité à ses propres chemins |
| Participant | Application mobile | Utilise uniquement l’application mobile |

---

# 2. Connexion au panel

## 2.1 Se connecter

1. Ouvrir l’URL du panel  
2. Saisir l’email et le mot de passe  
3. Cliquer sur **Se connecter**  
4. Accéder au tableau de bord selon le rôle  

**Information :**  
Seuls les comptes admin et établissement peuvent accéder au panel.

---

## 2.2 Se déconnecter

1. Aller en bas de la barre latérale  
2. Cliquer sur **Déconnexion**  
3. Retour à la page de connexion  

---

# 3. Tableau de bord

Le tableau de bord affiche une vue globale de la plateforme.

## Indicateurs affichés

- Nombre total de chemins  
- Chemins en attente (draft)  
- Chemins approuvés (published)  
- Chemins masqués (hidden)  
- Nombre d’utilisateurs  
- Nombre d’établissements  

---

# 4. Gestion des chemins

## 4.1 Consulter les chemins

1. Cliquer sur **Chemins**  
2. Visualiser la liste (titre, auteur, statut, étapes)  
3. Utiliser la recherche  
4. Filtrer par statut  

---

## 4.2 Approuver un chemin

1. Trouver le chemin  
2. Cliquer sur **✓**  
3. Confirmer  
4. Le statut devient **Approuvé**

**Remarque :**  
Les chemins créés par un admin sont automatiquement publiés.

---

## 4.3 Masquer un chemin

1. Cliquer sur l’icône œil barré  
2. Confirmer  
3. Le statut devient **Masqué**

---

## 4.4 Supprimer un chemin

1. Cliquer sur l’icône corbeille  
2. Confirmer  

**Attention :**  
Cette action est irréversible.

---

## 4.5 Créer un chemin

1. Cliquer sur **Créer**  
2. Remplir les informations  
3. Ajouter une vidéo (MP4 recommandé)  
4. Ajouter 2 à 6 étapes  
5. Valider  

Le chemin est publié automatiquement.

---

## 4.6 Voir les détails

- Cliquer sur **Détail**  
- Consulter la vidéo, les informations et les étapes  

---

# 5. Gestion des établissements

## 5.1 Consulter la liste

Affichage : nom, email, nombre de chemins, date de création  

---

## 5.2 Supprimer un établissement

1. Cliquer sur corbeille  
2. Confirmer  

**Attention :**  
Supprime également le compte utilisateur associé.

---

# 6. Gestion des utilisateurs

## 6.1 Consulter la liste

Tableau avec : nom, email, rôle  

---

## 6.2 Changer le rôle d’un utilisateur

Permet de passer un utilisateur en admin ou établissement.

1. Trouver l’utilisateur  
2. Cliquer :
   - Icône bouclier → Admin  
   - Icône bâtiment → Établissement  
3. Confirmer  
4. Le rôle est mis à jour immédiatement  

---

## 6.3 Supprimer un utilisateur

1. Cliquer sur corbeille  
2. Confirmer  

---

## 6.4 Protection du Super Admin

- Email : admin@tektal.com  
- Non modifiable  
- Non supprimable  
- Non rétrogradable  

---

## 6.5 Pagination

- 8 utilisateurs par page  
- Navigation en bas du tableau  

---

# 7. Espace Établissement

## 7.1 Accès

Vue limitée aux chemins liés à l’établissement  

---

## 7.2 Créer un chemin

- Destination automatique  
- Statut : **En attente**

---

## 7.3 Gestion des chemins

Un établissement peut :
- approuver  
- masquer ses propres chemins  

---

# 8. Bug connu — Vidéos en noir

## Description

Les vidéos apparaissent en noir dans le panel admin.  
Le son fonctionne mais l’image ne s’affiche pas.

---

## Cause technique

- Formats non supportés :
  - MOV (iPhone)  
  - HEVC (H.265)  
- Certains codecs ne sont pas compatibles avec les navigateurs  

---



## Conclusion

La partie admin de Tektal est une interface de gestion qui permet :

- de contrôler les contenus  
- de suivre les utilisateurs  
- de superviser l’application mobile  

Elle repose sur une architecture claire avec React et des hooks personnalisés pour une gestion efficace des données.