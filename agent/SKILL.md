# SKILL — BIDZONE

Guide court pour travailler sur le projet **BIDZONE** sans perdre le contexte. À lire avant toute tâche.

## Le projet en 30 secondes

BIDZONE est une plateforme de vente et d'achat par enchères en ligne. Le vendeur publie un produit avec un prix de départ et une durée d'enchère. Les acheteurs consultent les produits et proposent des offres supérieures au prix actuel. À la fin de l'enchère, le système identifie automatiquement le gagnant. L'admin supervise la plateforme.

Phrase à retenir : **« Le vendeur met son produit aux enchères et les acheteurs proposent leurs offres jusqu'à la fin de l'enchère. »**

## Utilisateurs

- **Acheteur** : recherche, consultation des produits, participation aux enchères, suivi des offres et consultation des résultats.
- **Vendeur** : publication des produits, définition du prix de départ, création et suivi des enchères, consultation des offres et du gagnant.
- **Admin** : gestion des utilisateurs, supervision des produits et des enchères, gestion des catégories et statistiques.

## Stack

Laravel MVC · Blade · Tailwind CSS · Preline UI · Alpine.js · MySQL · Git/GitHub.

## Design

Réutiliser le design system **Blog des Lauréats / Solicode** :

- Bleu `#0338AB`, accent `#2563EB`, blanc ou dark navy.
- Bordures fines, cartes arrondies 10–12 px, ombres discrètes.
- Manrope pour les titres publics, DM Sans pour l'interface, Inter pour les dashboards.
- Mode clair et sombre obligatoires.
- Ne pas inventer de nouvelles couleurs décoratives.

## Données

Tables principales : `User`, `Product`, `Category`, `Auction`, `Bid`.

Relations principales :
- Un vendeur peut publier plusieurs produits.
- Un produit appartient à une catégorie.
- Un produit peut avoir une enchère.
- Une enchère peut recevoir plusieurs offres.
- Un acheteur peut proposer plusieurs offres.
- Chaque offre appartient à un acheteur et à une enchère.

## Méthode de travail

1. Lire ce fichier et `RULES.md`.
2. Travailler sprint par sprint, une User Story à la fois.
3. Expliquer à Solaiman en arabe simple ce qui va être fait et pourquoi.
4. Vérifier le résultat avant de le livrer : fichiers présents, images non cassées, parcours testé.
5. Mettre à jour le rapport et le backlog quand une fonctionnalité change.

## État actuel

Sprint 0 terminé : analyse, cadrage, conception, maquette, présentation et rapport.

Prochaine étape : validation du sujet par le formateur, puis Sprint 1.
