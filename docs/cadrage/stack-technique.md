# Stack technique — BIDZONE

| Élément | Choix | Rôle dans le projet |
|---|---|---|
| Backend | Laravel (PHP) | Routes, contrôleurs, modèles, authentification, autorisations et logique métier en MVC |
| Frontend interactif | Alpine.js | Gestion des enchères, actualisation des offres, compte à rebours et interactions |
| Design | Tailwind CSS | Interface responsive et composants visuels cohérents |
| Base de données | MySQL | Utilisateurs, produits, catégories, enchères et offres |
| Versioning | Git et GitHub | Historique du code et sauvegarde du projet |

## Architecture

Le projet suit l'architecture **MVC** de Laravel :
- **Modèles :** relations entre utilisateurs, produits, catégories, enchères et offres.
- **Vues :** pages Blade stylées avec Tailwind CSS et interactions Alpine.js.
- **Contrôleurs :** gestion des produits, enchères, offres, utilisateurs et statistiques.

## Sécurité et autorisations
- Authentification obligatoire pour les actions sensibles.
- Rôles distincts : acheteur, vendeur et admin.
- Un acheteur peut consulter les produits et gérer ses propres offres.
- Un vendeur ne peut modifier que ses propres produits et enchères.
- L'admin supervise l'ensemble de la plateforme.
- Chaque nouvelle offre doit respecter les règles de l'enchère et être supérieure au prix actuel.

## Choix volontairement simples

Le paiement réel, la livraison, la géolocalisation et l'application mobile native sont hors périmètre afin de livrer un MVP complet et démontrable dans le délai du projet.
