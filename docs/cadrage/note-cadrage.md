# Note de cadrage — BIDZONE

## Nom du projet
**BIDZONE** — plateforme de vente et d'achat en ligne basée sur un système d'enchères.

## Contexte
Au Maroc, les achats et les ventes de produits se font souvent à travers des annonces en ligne et les réseaux sociaux. Cependant, ces méthodes ne proposent pas toujours un système organisé et transparent pour gérer les offres et les enchères.

## Problématique
Comment permettre aux vendeurs de proposer leurs produits aux enchères et aux acheteurs de participer facilement, tout en garantissant un suivi transparent des offres et du résultat final ?

## Solution proposée
Le vendeur publie un produit avec une description, des photos et un prix initial. Il définit également une date de début et une date de fin pour l'enchère. Les acheteurs consultent les produits disponibles et proposent des offres supérieures au prix actuel. À la fin de l'enchère, l'acheteur ayant proposé la meilleure offre remporte le produit.

## Utilisateurs et rôles
- **Acheteur :** créer un compte, consulter les produits, rechercher des articles, participer aux enchères et suivre ses offres.
- **Vendeur :** publier des produits, définir le prix initial et la durée de l'enchère, suivre les offres reçues.
- **Admin :** gérer les utilisateurs, contrôler les produits publiés, superviser les enchères et consulter les statistiques.

## Tables principales
1. **Utilisateur (User)** — acheteur, vendeur ou admin.
2. **Produit (Product)** — informations sur le produit publié.
3. **Catégorie (Category)** — classification des produits.
4. **Enchère (Auction)** — prix initial, prix actuel, date de début et date de fin.
5. **Offre (Bid)** — proposition de prix faite par un acheteur.

## Fonctionnalités du MVP
- Authentification et autorisations par rôle.
- Gestion des comptes acheteurs et vendeurs.
- Publication et gestion des produits.
- Recherche et filtres par nom et catégorie.
- Consultation des détails d'un produit.
- Création et gestion des enchères.
- Participation aux enchères avec une offre supérieure au prix actuel.
- Affichage du prix actuel et de l'historique des offres.
- Affichage du temps restant.
- Identification du gagnant à la fin de l'enchère.
- Dashboard de gestion pour l'administrateur.

## Hors périmètre
- Paiement réel par carte bancaire.
- Livraison et suivi des colis.
- Application mobile native.
- Intelligence artificielle.
- Géolocalisation en temps réel.

## Critères de réussite
- Un vendeur peut publier un produit et créer une enchère.
- Un acheteur peut consulter les produits et participer aux enchères.
- Chaque nouvelle offre doit être supérieure au prix actuel.
- Le système identifie automatiquement la meilleure offre à la fin de l'enchère.
- Chaque utilisateur ne voit que les données autorisées par son rôle.
- La démonstration présente un parcours complet, de la publication d'un produit jusqu'à la fin de l'enchère.
