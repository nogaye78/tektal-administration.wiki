# TEKTAL – Documentation (Partie Admin)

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