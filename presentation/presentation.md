---
marp: true
theme: artfit
paginate: true
size: 16:9
---

<!-- PAGE 1 : Page de garde -->
<!-- _class: lead logos -->

| ![Logo SoliCode](images/logo-solicode.png) | ![Logo OFPPT](images/logo-ofppt.png) |
|:---:|:---:|

# BIDZONE

## Plateforme de vente aux enchères en ligne

### Présentation du projet et des étapes de réalisation

**Présenté par :** Houssam Elmouden  
**Encadré par :** ES-SARRAJ Fouad  
**Établissement :** SoliCode Tanger — OFPPT

---

<!-- PAGE 2 : Plan -->

## Plan de la présentation

1. Vision produit et problématique
2. Cadrage et périmètre
3. Méthodologies : Design Thinking, 2TUP et Scrum
4. Analyse : empathie, personas et User Flow
5. Conception : UI Kit, maquette et diagrammes
6. Architecture technique et environnement
7. Product Backlog et planification des sprints
8. Réalisation : Sprint 0 à Sprint 3
9. Bilan, perspectives et conclusion

---

<!-- PAGE 3 : Présentation du projet -->

## 1. Présentation du projet

**BIDZONE** est une plateforme de vente aux enchères en ligne qui permet aux utilisateurs de découvrir des produits mis en vente et de participer à des enchères en proposant leurs offres.

La plateforme vise à faciliter les échanges entre les vendeurs et les acheteurs dans un environnement numérique organisé.

### Notre vision

> Moderniser la vente aux enchères en proposant une expérience en ligne simple, accessible et interactive.

### Nos objectifs

- Faciliter la publication des produits.
- Permettre aux utilisateurs de participer aux enchères.
- Organiser les produits et les informations des ventes.
- Simplifier le suivi des offres.
- Proposer une interface moderne et responsive.

---

<!-- PAGE 4 : Problématique -->
<!-- _class: big-quote -->

## 2. Problématique

La vente aux enchères traditionnelle présente plusieurs difficultés :

- Difficulté à participer aux enchères à distance.
- Manque de centralisation des annonces.
- Difficulté à suivre les différentes offres.
- Communication parfois compliquée entre vendeurs et acheteurs.
- Manque de visibilité sur les produits disponibles.

> **Comment faciliter la participation aux ventes aux enchères et améliorer les échanges entre vendeurs et acheteurs grâce à une plateforme en ligne accessible et organisée ?**

---

<!-- PAGE 5 : Solution proposée -->

## 3. Solution proposée : BIDZONE

Une plateforme qui propose :

- Consultation des produits mis aux enchères.
- Publication des produits par les vendeurs.
- Organisation des produits et des enchères.
- Participation des utilisateurs aux enchères.
- Proposition d'offres sur les produits.
- Consultation des informations des enchères.
- Gestion des produits et des informations par l'administration.

### Valeur ajoutée

Une expérience de vente aux enchères qui combine **accessibilité, interaction et simplicité**, en regroupant les différentes étapes de la vente dans une seule plateforme.

---

<!-- PAGE 6 : Vision Produit -->

## 4. Vision Produit

> Pour les personnes qui souhaitent vendre ou acheter des produits aux enchères, **BIDZONE** est une plateforme en ligne qui facilite la publication des produits et la participation aux enchères.
>
> Contrairement aux méthodes traditionnelles, BIDZONE centralise les annonces et facilite les échanges entre les différents utilisateurs.

### Objectif produit

Rendre les ventes aux enchères plus accessibles, simplifier la participation et améliorer l'organisation des transactions.

**BIDZONE — Enchérir simplement, acheter autrement.**

---

<!-- PAGE 7 : Périmètre -->
<!-- _class: columns -->

## 5. Périmètre du projet

### In-Scope — Vision cible

- Inscription et authentification.
- Consultation des produits.
- Recherche et filtrage des produits.
- Publication des annonces.
- Création et gestion des enchères.
- Participation aux enchères.
- Proposition et suivi des offres.
- Gestion des produits et des utilisateurs.

---

## 5. Périmètre du projet

### Out-of-Scope — Hors périmètre initial

- Application mobile native.
- Livraison physique directement gérée par la plateforme.
- Paiement bancaire avancé.
- Système de livraison intégré.
- Application de bureau.

---

<!-- PAGE 8 : Design Thinking -->

## 6. Méthodologie — Design Thinking

Nous avons commencé par comprendre les besoins des utilisateurs avant de concevoir la solution.

| Étape | Objectif |
|:---|:---|
| **Empathie** | Comprendre les utilisateurs |
| **Définition** | Identifier et formuler le problème |
| **Idéation** | Proposer des solutions |
| **Prototype** | Créer une première maquette |
| **Test** | Vérifier et améliorer le prototype |

---

<!-- PAGE 9 : Empathie démarche -->

## 7. Phase d'empathie — Démarche

Avant de concevoir la solution, nous avons étudié les besoins, les attentes et les difficultés potentielles des futurs utilisateurs.

### Notre démarche

- Identifier les utilisateurs cibles.
- Comprendre leurs habitudes d'achat et de vente.
- Identifier leurs frustrations.
- Déterminer leurs attentes.
- Comprendre les difficultés liées aux enchères.
- Transformer les observations en besoins fonctionnels.

---

<!-- PAGE 10 : Carte d'empathie -->
<!-- _class: columns -->

## 8. Carte d'empathie — Acheteur

### Pense et ressent

Trouver un produit intéressant au bon prix et avoir une chance de remporter l'enchère.

### Voit

Des produits proposés à la vente, des prix et des offres d'autres participants.

### Entend

Des recommandations, des avis et des informations sur les ventes aux enchères.

---

## 8. Carte d'empathie — Acheteur

### Dit et fait

Recherche des produits, compare les offres et participe aux enchères.

### Difficultés — Pains

Manque de visibilité · Difficulté à suivre les offres · Incertitude sur le résultat de l'enchère.

### Bénéfices attendus — Gains

Participer facilement · Suivre les enchères · Trouver des produits intéressants.

---

<!-- PAGE 11 : Empathie vendeur -->
<!-- _class: columns -->

## 9. Empathie — Vendeur

### Objectifs

- Publier ses produits.
- Présenter les informations des produits.
- Organiser ses ventes aux enchères.
- Atteindre des acheteurs intéressés.

### Difficultés

- Difficulté à présenter les produits.
- Manque de visibilité des annonces.
- Organisation des ventes parfois compliquée.

---

## 9. Empathie — Vendeur

### Besoin principal

Une interface simple et pratique pour publier les produits, gérer les annonces et organiser les ventes aux enchères.

---

<!-- PAGE 12 : Personas -->

## 10. Personas

| Persona | Profil | Objectif | Difficulté |
|:---|:---|:---|:---|
| **Youssef**, 24 ans | Étudiant | Acheter un produit intéressant | Suivre les offres |
| **Sara**, 28 ans | Jeune active | Participer aux enchères | Manque de temps |
| **Amine**, 35 ans | Vendeur | Mettre ses produits en vente | Gérer les annonces |
| **Administrateur** | Gestionnaire | Organiser la plateforme | Contrôler les contenus |

---

<!-- PAGE 13 : Définition et solution -->
<!-- _class: columns -->

## 11. Définition et solution

### Problème identifié

Les utilisateurs ont besoin d'une plateforme qui facilite la publication des produits, la participation aux enchères et le suivi des offres.

### Solution retenue

- Une plateforme de vente aux enchères en ligne.
- Une interface de consultation des produits.
- Un espace de publication des annonces.
- Un système de participation aux enchères.
- Une interface de gestion des informations.

---

<!-- PAGE 14 : User Flow client -->

## 12. User Flow — Parcours acheteur

Le parcours décrit les étapes entre l'arrivée sur BIDZONE et la participation à une enchère.

1. Accéder à la plateforme.
2. Découvrir la page d'accueil.
3. Créer un compte ou se connecter.
4. Explorer les produits disponibles.
5. Consulter les détails d'un produit.
6. Consulter les informations de l'enchère.
7. Participer à l'enchère.
8. Proposer une offre.
9. Suivre l'évolution de l'enchère.

**Objectif :** proposer un parcours simple, cohérent et intuitif.

---

<!-- PAGE 15 : User Flow admin / schéma -->
<!-- _class: big-quote -->

## 13. User Flow — Schéma des parcours

**Acheteur**

> Accueil → Catalogue → Produit → Détails de l'enchère → Participation → Proposition d'offre → Suivi de l'enchère

**Vendeur**

> Espace vendeur → Publication du produit → Informations de l'enchère → Gestion de l'annonce

**Administrateur**

> Espace Admin → Gestion des utilisateurs → Gestion des produits → Contrôle de la plateforme

---

<!-- PAGE 16 : 2TUP -->
<!-- _class: columns -->

## 14. Processus 2TUP

### Branche fonctionnelle

- Identification des utilisateurs.
- Analyse des besoins.
- Définition des fonctionnalités.
- Parcours utilisateurs.
- Identification des règles métier.
- Diagrammes fonctionnels.

---

## 14. Processus 2TUP

### Branche technique

- Choix des technologies.
- Conception de la base de données.
- Organisation du code.
- Définition de l'architecture.
- Séparation des responsabilités.

> Les deux branches convergent vers la conception et la réalisation.

---

<!-- PAGE 17 : Cas d'utilisation + classes -->
<!-- _class: columns -->

## 15. Conception — Cas d'utilisation et classes

### Cas d'utilisation

- **Acheteur :** consulter les produits et participer aux enchères.
- **Vendeur :** publier et gérer ses produits.
- **Administrateur :** gérer les utilisateurs et les informations de la plateforme.

### Diagramme de classes

Les classes principales seront définies selon le cahier des charges et la conception réelle du projet.

- Identification des attributs.
- Définition des méthodes.
- Identification des relations entre les classes.

> Diagrammes détaillés : `docs/conception/`.

---

<!-- PAGE 18 : UI Kit -->

## 16. UI Kit & Identité visuelle

BIDZONE adopte une identité visuelle moderne et professionnelle.

- Interface claire et responsive.
- Navigation simple.
- Mise en valeur des produits.
- Informations des enchères faciles à consulter.
- Boutons d'action visibles.

### Palette de couleurs

| Couleur | Hex |
|:---|:---|
| Noir | `[Code couleur]` |
| Couleur principale | `[Code couleur]` |
| Couleur secondaire | `[Code couleur]` |
| Gris | `[Code couleur]` |
| Blanc | `#FFFFFF` |

---

<!-- PAGE 19 : Maquette accueil -->

## 17. Maquette de la page d'accueil

La maquette représente la première expérience de l'utilisateur sur BIDZONE.

### Sections principales

1. **Header :** logo, navigation et authentification.
2. **Hero Section :** présentation de la plateforme.
3. **Enchères :** présentation des ventes disponibles.
4. **Produits :** découverte des produits.
5. **Comment ça marche :** explication du fonctionnement.
6. **Appel à l'action :** invitation à participer.
7. **Footer :** informations et liens utiles.

---

<!-- PAGE 20 : Scrum -->

## 18. Organisation du projet — Scrum

### Les rôles

- **Product Owner :** définit les besoins et priorise les fonctionnalités.
- **Scrum Master :** facilite l'organisation et le respect de Scrum.
- **Development Team :** analyse, conçoit, développe et teste la plateforme.

### Les événements

Sprint Planning · Daily Scrum · Sprint Review · Sprint Retrospective

### Les artefacts

Product Backlog · Sprint Backlog · Incrément

---

<!-- PAGE 21 : Architecture technique -->

## 19. Architecture technique

L'architecture technique de BIDZONE est définie selon les technologies et l'organisation réellement utilisées dans le projet.

| Élément | Responsabilité |
|:---|:---|
| **Presentation Layer** | Interface utilisateur et interactions |
| **Business Logic Layer** | Règles métier et gestion des fonctionnalités |
| **Data Access Layer** | Accès aux données et opérations CRUD |
| **Base de données** | Stockage des informations |

> Utilisateur ↔ Présentation ↔ Logique métier ↔ Accès aux données ↔ Base de données

**Principe :** séparer les responsabilités pour faciliter la maintenance et l'évolution du projet.

---

<!-- PAGE 22 : Environnement technique -->

## 20. Préparation de l'environnement technique

### Initialisation du projet

- Initialisation du dépôt Git et organisation de l'espace de travail.
- Préparation de la structure documentaire.
- Installation et configuration de l'environnement de développement.
- Préparation de Laravel.
- Configuration de la base de données `[SGBD utilisé]`.
- Création des premiers éléments du projet.
- Préparation des tests.

### Technologies utilisées

- Backend : `[Technologie]`
- Frontend : `[Technologies]`
- Base de données : `[SGBD]`
- Gestion de versions : Git / GitHub

---

<!-- PAGE 23 : Product Backlog -->

## 21. Product Backlog initial

| ID | User Story | Priorité |
|:---|:---|:---|
| US01 | Créer un compte | Must |
| US02 | Se connecter | Must |
| US03 | Consulter les produits | Must |
| US04 | Consulter les détails d'une enchère | Must |
| US05 | Publier un produit | Must |
| US06 | Créer une enchère | Must |
| US07 | Participer à une enchère | Must |
| US08 | Proposer une offre | Must |
| US09 | Gérer les utilisateurs | Should |

*Priorisation initiale selon la méthode MoSCoW. Détail : `scrum/product-backlog.md`.*

---

<!-- PAGE 24 : Planification des sprints -->

## 22. Planification des sprints

| Sprint | Objectif principal |
|:---|:---|
| **Sprint 0** | Cadrage, analyse, conception et préparation technique |
| **Sprint 1** | Fondations du projet et premières fonctionnalités |
| **Sprint 2** | Gestion des produits et des annonces |
| **Sprint 3** | Fonctionnalités liées aux enchères et aux offres |
| **Sprint 4** | Administration, tests et améliorations |

---

<!-- PAGE 25 : Sprint 0 -->

## 23. Sprint 0 — Cadrage initial & conception

### Objectif : préparer le projet

- Vision produit et analyse des besoins.
- Identification des utilisateurs.
- Carte d'empathie et personas.
- Définition des parcours utilisateurs.
- Préparation du Product Backlog.
- Organisation du dépôt Git.
- Préparation de l'environnement technique.

> **Résultat :** une base de travail pour construire BIDZONE.

---

<!-- PAGE 26 : Sprint Review 0 -->
<!-- _class: columns -->

## 24. Sprint Review 0

### Points à valider

- Cohérence de la vision produit.
- Pertinence des besoins identifiés.
- Validation des personas.
- Validation du parcours utilisateur.
- Cohérence de la conception.
- Préparation technique.

---

<!-- PAGE 27 : Rétrospective 0 -->
<!-- _class: columns -->

## 25. Sprint Retrospective 0

### Ce qui a bien fonctionné

- Compréhension du besoin.
- Organisation du travail.
- Définition des premières fonctionnalités.
- Première conception de la solution.

### Difficultés rencontrées

- Définition du périmètre fonctionnel.
- Organisation des tâches.
- Choix des priorités.
- Préparation de l'environnement technique.

### Actions d'amélioration

Mieux estimer les tâches · Améliorer l'organisation · Vérifier régulièrement les livrables · Prioriser les fonctionnalités essentielles

---

<!-- PAGE 28 : Sprint 1 -->

## 26. Sprint 1 — [Titre réel du sprint]

### Objectif : [Objectif réel]

Travail réalisé :

- [Tâche réalisée 1].
- [Tâche réalisée 2].
- [Tâche réalisée 3].
- [Tâche réalisée 4].
- [Tâche réalisée 5].

> **Résultat :** [Résultat réellement obtenu].

*Insérer ici les captures réelles du projet.*

---

<!-- PAGE 29 : Sprint 2 -->

## 27. Sprint 2 — [Titre réel du sprint]

### Objectif : [Objectif réel]

Travail réalisé :

- [Tâche réalisée 1].
- [Tâche réalisée 2].
- [Tâche réalisée 3].
- [Tâche réalisée 4].
- Organisation des fichiers du projet.

> **Résultat :** [Résultat réellement obtenu].

*Insérer ici les captures réelles du projet.*

---

<!-- PAGE 30 : Sprint 3 -->

## 28. Sprint 3 — [Titre réel du sprint]

### Objectif : [Objectif réel]

Travail réalisé :

- [Fonctionnalité réalisée 1].
- [Fonctionnalité réalisée 2].
- [Fonctionnalité réalisée 3].
- [Amélioration technique réalisée].
- Vérification du fonctionnement.

> **Résultat :** [Résultat réellement obtenu].

*Insérer ici les captures réelles du projet.*

---

<!-- PAGE 31 : Interfaces + responsabilités -->
<!-- _class: columns -->

## 29. Interfaces et travail en équipe

### Interfaces réalisées

- Page d'accueil.
- Catalogue des produits.
- Détails d'un produit.
- Interface de publication.
- Interface de participation aux enchères.
- Espace de gestion.

*Insérer uniquement les captures des interfaces réellement développées.*

### Répartition des responsabilités

- Tâches définies pendant le Sprint Planning.
- Fichiers organisés selon les responsabilités.
- Travail intégré et vérifié avec Git et GitHub.

> **Objectif :** organiser le travail et faciliter la collaboration.

---

<!-- PAGE 32 : Bilan -->

## 30. Bilan du projet

| Sprint | Apport principal |
|:---|:---|
| Sprint 0 | Cadrage, analyse et conception |
| Sprint 1 | [Apport réel] |
| Sprint 2 | [Apport réel] |
| Sprint 3 | [Apport réel] |

### Compétences mobilisées

Analyse des besoins · Design Thinking · Scrum · 2TUP · Conception UML · Développement Web · Gestion de base de données · Git / GitHub · Travail en équipe

---

<!-- PAGE 33 : Perspectives -->

## 31. Perspectives d'évolution

La vision de BIDZONE peut évoluer progressivement. Prochaines étapes :

- Améliorer l'expérience utilisateur.
- Développer les fonctionnalités restantes.
- Améliorer la gestion des enchères.
- Renforcer la sécurité de la plateforme.
- Ajouter des fonctionnalités de suivi.
- Optimiser l'interface responsive.
- Effectuer des tests et améliorer les performances.

> Chaque amélioration rapproche BIDZONE de son objectif : simplifier les ventes aux enchères en ligne.

---

<!-- PAGE 34 : Conclusion -->
<!-- _class: lead -->

## 32. Conclusion

BIDZONE est un projet qui vise à moderniser les ventes aux enchères en ligne.

- Comprendre les besoins des utilisateurs.
- Concevoir une solution adaptée.
- Développer les fonctionnalités progressivement.
- Organiser le projet avec une méthodologie Agile.
- Améliorer l'expérience des acheteurs et des vendeurs.

### Merci pour votre attention !

**BIDZONE — Enchérir simplement, acheter autrement.**
