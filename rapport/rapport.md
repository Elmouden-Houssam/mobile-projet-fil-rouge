---
layout: default
title: Rapport — BIDZONE
---

# Rapport — BIDZONE

**Plateforme de vente aux enchères en ligne**

Réalisé par : Elmouden Houssam 
Filière : Développement Full-Stack — Solicode  
Encadré par : ES-SARRAJ Fouad

#### Table des matières

- [Remerciements](#remerciements)
- [Introduction](#introduction)
- [Contexte du projet](#contexte-du-projet)
- [Cahier des charges](#cahier-des-charges)
- [Méthodologie de travail](#méthodologie-de-travail)
  - [Méthodologie Scrum](#méthodologie-scrum)
  - [Processus 2TUP](#processus-2tup)
  - [Design Thinking](#design-thinking)
- [Planification](#planification)
- [Branche fonctionnelle](#branche-fonctionnelle)
  - [Carte d'empathie](#carte-dempathie)
  - [Définition du problème](#définition-du-problème)
  - [Idéation](#idéation)
  - [Diagramme de cas d'utilisation](#diagramme-de-cas-dutilisation)
- [Branche technique](#branche-technique)
  - [Stack technologique](#stack-technologique)
  - [Architecture logicielle](#architecture-logicielle)
  - [Prototype (fonctionnalités, classes)](#prototype-fonctionnalités-classes)
- [Conception](#conception)
  - [Diagramme de classes](#diagramme-de-classes)
  - [Maquettes](#maquettes)
- [Réalisation](#réalisation)
  - [Interfaces](#interfaces)
- [Conclusion](#conclusion)

## Remerciements

Je remercie l'équipe pédagogique de Solicode et mon formateur pour l'encadrement de ce projet File Rouge, ainsi que les personnes dont les expériences d'achat et de vente ont inspiré le sujet.

## Introduction

**BIDZONE** est une plateforme web de vente aux enchères en ligne. Elle permet aux vendeurs de publier des produits en définissant un prix initial et une durée pour chaque enchère. Les acheteurs peuvent consulter les produits disponibles et proposer des offres supérieures au prix actuel.

À la fin de l'enchère, l'offre la plus élevée détermine le gagnant.

L'objectif est simple : faciliter les échanges entre vendeurs et acheteurs grâce à un système d'enchères transparent, accessible et organisé.

## Contexte du projet

Aujourd'hui, la vente de produits se fait principalement à travers les boutiques, les réseaux sociaux et les plateformes de petites annonces. Cependant, ces moyens ne proposent pas toujours un système organisé permettant à plusieurs acheteurs de proposer leurs prix pour un même produit.

Le vendeur peut avoir des difficultés à trouver le meilleur acheteur, tandis que les acheteurs ne disposent pas toujours d'un moyen transparent pour suivre les offres et connaître le prix actuel.

BIDZONE répond à ce besoin avec une plateforme web qui centralise la publication des produits, la participation aux enchères et la désignation du gagnant.

## Cahier des charges

### Acteurs

- **Acheteur** : crée un compte, consulte les produits, recherche des enchères, propose des offres et consulte les résultats.
- **Vendeur** : crée un compte, publie ses produits, définit le prix initial et la durée de l'enchère, puis suit les offres reçues.
- **Administrateur** : gère les utilisateurs, supervise les produits et contrôle les activités de la plateforme.

### Fonctionnalités du MVP

- Authentification et autorisations par rôle.
- Gestion des comptes acheteurs et vendeurs.
- Publication de produits avec titre, description, prix initial et photos.
- Organisation des produits par catégories.
- Définition d'une date de début et d'une date de fin pour chaque enchère.
- Consultation et recherche des produits disponibles.
- Participation aux enchères avec des offres supérieures au prix actuel.
- Affichage du prix actuel et de l'historique des offres.
- Suivi des enchères par les vendeurs.
- Clôture des enchères et identification du gagnant.
- Gestion des utilisateurs et supervision par l'administrateur.

### Hors périmètre

Paiement réel par carte bancaire, livraison intégrée, application mobile native, géolocalisation et intelligence artificielle.

## Méthodologie de travail

### Méthodologie Scrum

Scrum organise le travail en sprints courts avec une livraison progressive. Le Product Backlog contient **14 User Stories priorisées**.

- **Transparence** : avancement visible dans le backlog et les revues de sprint.
- **Inspection** : revue à la fin de chaque sprint pour vérifier les fonctionnalités réalisées.
- **Adaptation** : ajustement du plan selon les retours du formateur et les difficultés rencontrées.

#### Organisation en sprints

- **Sprint 0** : analyse, cadrage, conception, maquette et présentation.
- **Sprint 1** : socle Laravel, authentification, rôles, consultation et recherche des produits.
- **Sprint 2** : publication des produits, configuration des enchères et participation des acheteurs.
- **Sprint 3** : clôture des enchères, désignation des gagnants, administration et tests.

### Processus 2TUP

La méthode **2TUP** sépare deux branches qui avancent en parallèle :

- **Branche fonctionnelle** : utilisateurs, besoins, parcours et règles métier.
- **Branche technique** : architecture, technologies, sécurité et données.

Les deux branches se rejoignent dans la phase de réalisation : conception, développement, tests et livraison.

```mermaid
flowchart LR
    F["Branche fonctionnelle<br/>Besoins et parcours"] --> R["Réalisation"]
    T["Branche technique<br/>Architecture et stack"] --> R
    R --> L["Livraison progressive<br/>Sprint par sprint"]
```

*Figure 1 — Processus 2TUP appliqué à BIDZONE.*

### Design Thinking

Le Design Thinking place l'utilisateur au centre du projet :

1. **Empathize** : comprendre les besoins et les difficultés des acheteurs et des vendeurs.
2. **Define** : formuler le problème lié à la vente et à la transparence des offres.
3. **Ideate** : proposer un système de publication, d'enchères et de désignation du gagnant.
4. **Prototype** : concevoir une maquette des principales interfaces.
5. **Test** : observer les parcours, recueillir les retours et améliorer la solution.

## Planification

| Sprint | Objectif | Livrables |
|---|---|---|
| Sprint 0 | Comprendre et cadrer | Empathie, personas, note de cadrage, maquette, backlog |
| Sprint 1 | Fondations | Laravel, MySQL, authentification, rôles, consultation et recherche |
| Sprint 2 | Cœur métier | Publication des produits, catégories, enchères et offres |
| Sprint 3 | Finalisation | Clôture, gagnants, administration, tests et présentation |

## Branche fonctionnelle

### Carte d'empathie

**L'acheteur** souhaite trouver des produits intéressants à un prix avantageux. Il veut connaître le prix actuel, suivre les offres des autres participants et savoir s'il a remporté l'enchère.

**Le vendeur** souhaite vendre ses produits au meilleur prix. Il veut atteindre plusieurs acheteurs, publier facilement ses produits et suivre les offres reçues sans gérer les échanges manuellement.

### Définition du problème

Comment permettre aux vendeurs de proposer leurs produits aux enchères et aux acheteurs de participer facilement, tout en garantissant un système transparent pour suivre les offres et déterminer le gagnant ?

### Idéation

La solution retenue combine quatre idées principales :

- Publication des produits avec description, photos et prix initial.
- Définition d'une durée pour chaque enchère.
- Participation des acheteurs avec des offres supérieures au prix actuel.
- Clôture automatique ou contrôlée de l'enchère et identification de l'offre gagnante.

### Diagramme de cas d'utilisation

```mermaid
flowchart LR
    Acheteur((Acheteur)) --> A["Créer un compte"]
    Acheteur --> B["Consulter les produits"]
    Acheteur --> C["Rechercher un produit"]
    Acheteur --> D["Participer à une enchère"]
    Acheteur --> E["Consulter ses offres"]
    Acheteur --> F["Consulter les résultats"]

    Vendeur((Vendeur)) --> G["Publier un produit"]
    Vendeur --> H["Définir le prix et la durée"]
    Vendeur --> I["Gérer ses produits"]
    Vendeur --> J["Suivre les offres reçues"]

    Admin((Administrateur)) --> K["Gérer les utilisateurs"]
    Admin --> L["Superviser les produits"]
    Admin --> M["Superviser les enchères"]
```

*Figure 2 — Cas d'utilisation principaux de BIDZONE.*

## Branche technique

### Stack technologique

| Domaine | Technologies |
|---|---|
| Backend | PHP, Laravel, architecture MVC |
| Frontend | Blade, Tailwind CSS, Alpine.js |
| Base de données | MySQL, migrations versionnées |
| Authentification | Laravel, rôles et Policies |
| Versioning | Git et GitHub |
| Diagrammes | Mermaid |

Le design reprend le système visuel du projet **Blog des Lauréats** : bleu profond `#0338AB`, accent `#2563EB`, surfaces claires, bordures fines et cartes arrondies.

### Architecture logicielle

```mermaid
flowchart LR
    U["Utilisateur"] --> V["Vue Blade<br/>Tailwind CSS et Alpine.js"]
    V --> C["Contrôleur Laravel"]
    C --> P["Policies et validation"]
    C --> M["Modèles Eloquent"]
    M --> D[("MySQL")]
    D --> M
    M --> C
    C --> V
    V --> U
```

*Figure 3 — Architecture MVC de BIDZONE.*

Les règles de sécurité principales sont :

- Un acheteur ne peut proposer une offre que sur une enchère active.
- Une offre doit être supérieure au prix actuel.
- Un vendeur ne peut pas enchérir sur son propre produit.
- Un vendeur ne peut gérer que ses propres produits.
- L'administrateur supervise les utilisateurs, les produits et les enchères.

### Prototype (fonctionnalités, classes)

Le prototype du Sprint 0 est consacré à la conception du parcours principal et des interfaces. Les classes métier prévues sont :

- **User** : nom, email, mot de passe et rôle.
- **Category** : nom, description et image.
- **Product** : titre, description, photos, prix initial et vendeur.
- **Auction** : date de début, date de fin, prix actuel, statut et gagnant.
- **Bid** : montant proposé, date de l'offre, acheteur et enchère.

Ces classes représentent les principales données nécessaires au fonctionnement de la plateforme.

## Conception

### Diagramme de classes

```mermaid
classDiagram
    User "1" --> "0..*" Product : publie
    Category "1" --> "0..*" Product : classe
    Product "1" --> "1" Auction : possède
    Auction "1" --> "0..*" Bid : reçoit
    User "1" --> "0..*" Bid : propose
    User "0..1" --> "0..*" Auction : remporte

    class User {
        name
        email
        password
        role
    }

    class Category {
        name
        description
    }

    class Product {
        title
        description
        initialPrice
        images
    }

    class Auction {
        startDate
        endDate
        currentPrice
        status
    }

    class Bid {
        amount
        createdAt
    }
```

*Figure 4 — Diagramme de classes simplifié de BIDZONE.*

### Maquettes

La maquette de BIDZONE présente une interface simple et moderne adaptée aux acheteurs et aux vendeurs.

Les principales interfaces prévues sont :

- Page d'accueil avec les enchères disponibles.
- Liste des produits avec recherche et catégories.
- Page de détail d'un produit avec prix actuel et temps restant.
- Formulaire de publication d'un produit.
- Espace personnel pour suivre les enchères et les offres.

![Maquette BIDZONE](images/bidzone-maquette.png)

*Figure 5 — Maquette de l'interface BIDZONE.*

## Réalisation

Au Sprint 0, la réalisation concerne principalement l'analyse, le cadrage, la conception et la préparation des interfaces. Le développement Laravel démarre au Sprint 1 après validation du sujet et de la conception.

### Interfaces

Les interfaces principales de BIDZONE sont organisées autour de deux parcours :

**Parcours acheteur :**
- Découvrir les produits disponibles.
- Consulter les détails d'une enchère.
- Proposer une offre.
- Suivre ses participations et consulter les résultats.

**Parcours vendeur :**
- Publier un produit.
- Définir les paramètres de l'enchère.
- Consulter les offres reçues.
- Suivre l'état de ses enchères.

![Interface d'une enchère BIDZONE](images/bidzone-auction.png)

*Figure 6 — Interface de détail d'une enchère BIDZONE.*

## Conclusion

BIDZONE répond à un besoin lié à l'achat et à la vente de produits : proposer un espace où les vendeurs peuvent publier leurs produits et où les acheteurs peuvent participer à des enchères transparentes.

La plateforme permet de définir un prix initial, de recevoir plusieurs offres et d'identifier le gagnant à la fin de l'enchère.

Le projet suit une organisation progressive basée sur Scrum et 2TUP. Il permet de mettre en pratique des compétences Full-Stack : authentification, gestion des rôles, relations MySQL, publication des produits, gestion des enchères et validation des offres.

L'objectif final est de proposer une plateforme simple, accessible et fiable pour faciliter la vente aux enchères en ligne.
