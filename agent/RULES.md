# RULES — BIDZONE

Règles simples et obligatoires pour Solaiman, le formateur et tout agent qui travaille sur le projet.

## Communication

1. Expliquer à Solaiman en **français simple et clair**.
2. Les documents pour le formateur peuvent être en français, avec un résumé en arabe pour Solaiman.
3. Une idée à la fois, avec un exemple concret qu'il peut répéter.

## Produit

4. Le cœur du projet est **la gestion des enchères en ligne** : publication des produits, prix de départ, offres, prix actuel, temps restant et identification du gagnant.
5. Ne pas transformer BIDZONE en marketplace classique sans système d'enchères.
6. Hors périmètre : paiement réel, livraison intégrée, géolocalisation, application mobile native et intelligence artificielle.
7. Ne pas ajouter une fonctionnalité hors backlog sans accord de Solaiman.

## Design

8. Utiliser uniquement le design system Blog des Lauréats : bleu `#0338AB`, accent `#2563EB`, neutres et bordures fines.
9. Tailwind CSS pour le style, Preline UI pour les composants interactifs et Alpine.js pour les interactions légères.
10. Ne jamais changer les couleurs ou l'identité visuelle sans l'accord de Solaiman.
11. Toute interface doit être responsive et fonctionner en mode clair et sombre.

## Code et données

12. Laravel MVC : contrôleurs minces, validation côté serveur et Policies pour les autorisations.
13. Un acheteur consulte ses propres offres ; un vendeur gère uniquement ses produits et ses enchères. L'admin peut superviser la plateforme.
14. Une offre doit toujours être supérieure au prix actuel de l'enchère.
15. Le système doit identifier automatiquement l'offre la plus élevée à la fin de chaque enchère.
16. Les informations des utilisateurs ne doivent pas être affichées publiquement sans autorisation.

## Qualité

17. Vérifier avant livraison : liens, images, formulaires, rôles et parcours principal.
18. Ne pas déclarer une fonctionnalité terminée sans l'avoir testée.
19. Garder le rapport, la présentation et le backlog synchronisés avec le code.
20. En cas de doute sur le périmètre, demander à Solaiman avant de coder.
