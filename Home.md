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

## Solution en cours

Conversion en MP4 (H.264) via Cloudinary :

```javascript
const url = data.secure_url.replace("/upload/", "/upload/vc_h264,f_mp4/");# TEKTAL – Documentation (Partie Admin)

## Présentation générale

L’application Tektal (Admin) est une interface web destinée aux administrateurs.  
Elle permet de gérer les contenus de la plateforme, notamment :

- Les chemins (paths)  
- Les vidéos  
- Les utilisateurs connectés  
- Une vue globale via le dashboard  

L’objectif principal est de centraliser la gestion de l’application mobile depuis une interface simple et efficace.

---

## Architecture générale

L’application est construite avec une architecture frontend moderne basée sur React.

### Organisation principale

- `pages/` : contient les différentes pages de l’admin  
- `components/` : composants réutilisables (cartes, tableaux, etc.)  
- `api/hooks/` : hooks personnalisés pour récupérer les données  
- `assets/` : images, icônes, etc.

---

## Dashboard

Le Dashboard est la page principale de l’admin.

### Objectif
Donner une vue d’ensemble de l’application.

### Contenu
- Nombre de chemins  
- Nombre d’utilisateurs connectés  
- Aperçu des activités récentes  
- Statistiques générales  

### Fonctionnement
Le dashboard utilise des hooks comme :

- `usePathsList` : récupère la liste des chemins  
- `useConnectedUsers` : récupère les utilisateurs actifs  

Ces données sont affichées sous forme de cartes et widgets visuels.

---

## Gestion des chemins (Paths)

### Objectif
Permettre à l’admin de créer et gérer des chemins.

### Fonctionnalités
- Créer un chemin  
- Voir la liste des chemins  
- Accéder aux détails d’un chemin  

### Logique
Un chemin représente un ensemble structuré de contenus, généralement des vidéos.  
Il est utilisé dans l’application mobile pour guider l’utilisateur.

---

## Gestion des vidéos

### Objectif
Gérer les vidéos associées aux chemins.

### Fonctionnalités
- Ajouter une vidéo  
- Associer une vidéo à un chemin  
- Lire une vidéo  

### Limitation actuelle

Il existe actuellement un bug technique dans l’application admin :

- Les vidéos ne sont pas lisibles  
- Elles s’affichent avec un écran noir  
- Le contenu vidéo n’est pas visible  

Cette limitation est en cours de résolution.

---

## Utilisateurs connectés

### Objectif
Voir les utilisateurs actifs sur la plateforme.

### Fonctionnalités
- Afficher les utilisateurs connectés en temps réel  
- Suivre l’activité globale  

### Fonctionnement
Utilisation du hook :

- `useConnectedUsers`

---

## Communication avec l’application mobile

L’admin est connecté à la même base de données que l’application mobile.

### Principe
- Le mobile envoie les données (chemins, vidéos, etc.)  
- L’admin lit et gère ces données  

---

## Hooks personnalisés

Les hooks permettent de centraliser les appels de données.

### Exemples

- `usePathsList`  
  Récupère la liste des chemins  

- `useConnectedUsers`  
  Récupère les utilisateurs connectés  

### Avantages
- Code plus propre  
- Réutilisable  
- Séparation entre interface et logique de données  

---

## Logique globale de l’application

1. L’administrateur accède à l’application  
2. Le dashboard affiche les données globales  
3. L’administrateur peut :
   - créer un chemin  
   - ajouter des vidéos  
   - consulter les utilisateurs 
   - Changer le rôle ou le statut d’un utilisateur pour le passer en **Admin** ( accès complet à toutes les fonctionnalités de l’administration) ou en  **Établissement** (accès limité aux fonctionnalités spécifiques aux établissements)


4. Les données sont synchronisées avec l’application mobile  

---

## Conclusion

La partie admin de Tektal est une interface de gestion qui permet :

- de contrôler les contenus  
- de suivre les utilisateurs  
- de superviser l’application mobile  

Elle repose sur une architecture claire avec React et des hooks personnalisés pour une gestion efficace des données.