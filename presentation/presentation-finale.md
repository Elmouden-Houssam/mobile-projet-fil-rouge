---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Space+Grotesk:wght@500;600;700&display=swap');
  :root { --ink: #10243e; --green: #0338AB; --aqua: #00a9b7; --orange: #2563EB; --paper: #f6f9fc; --muted: #64748b; }
  section { font-family: 'DM Sans', Arial, sans-serif; color: var(--ink); background: var(--paper); padding: 54px 70px 50px; font-size: 24px; line-height: 1.35; }
  h1, h2, h3 { font-family: 'Space Grotesk', Arial, sans-serif; color: var(--ink); }
  h1 { font-size: 58px; letter-spacing: -1.8px; margin: 0 0 12px; }
  h2 { font-size: 36px; letter-spacing: -1px; margin: 0 0 25px; }
  h3 { font-size: 23px; margin: 0 0 9px; color: var(--green); }
  h2::after { content: ''; display: block; width: 56px; height: 5px; margin-top: 11px; background: var(--orange); border-radius: 4px; }
  p, li { font-size: 23px; }
  ul { padding-left: 1.15em; }
  li { margin: 9px 0; }
  strong { color: var(--green); }
  table { width: 100%; border-collapse: separate; border-spacing: 0; overflow: hidden; border-radius: 12px; font-size: 20px; }
  th { background: var(--green); color: white; padding: 12px 16px; text-align: left; }
  td { padding: 13px 16px; background: white; border-bottom: 2px solid var(--paper); }
  tr:last-child td { border-bottom: 0; }
  code { font-size: 17px; }
  section::after { color: var(--green); font-weight: 700; }
  section.title { color: white; background: linear-gradient(125deg, #06264A 0%, #0338AB 58%, #2563EB 100%); }
  section.title h1, section.title h2, section.title strong { color: white; }
  section.title h2::after { background: var(--orange); }
  section.title::before { content: ''; position: absolute; width: 520px; height: 520px; border: 70px solid rgba(37,99,235,.24); border-radius: 50%; right: -210px; top: -260px; }
  section.title::after { color: white; }
  .logos { position: absolute; top: 42px; right: 65px; display: flex; gap: 18px; align-items: center; }
  .logos img { height: 88px; width: auto; max-width: 220px; object-fit: contain; }
  .identity { margin-top: 28px; }
  .identity p { margin: 5px 0; font-size: 20px; }
  .agenda { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .agenda div { padding: 17px 20px; border-radius: 12px; background: white; font-size: 22px; }
  .agenda strong { margin-right: 12px; color: var(--orange); font-size: 25px; }
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 34px; align-items: center; }
  .screens { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; align-items: start; }
  .screens img { width: 100%; height: 390px; object-fit: cover; object-position: top; border-radius: 12px; box-shadow: 0 8px 24px rgba(16,36,62,.16); }
  .screens p { grid-column: 1 / -1; margin: 0; color: var(--muted); font-size: 17px; }
  .uml-grid { display: grid; grid-template-columns: 1fr 1.25fr 1.25fr; gap: 14px; align-items: stretch; }
  .uml-panel { padding: 14px; border-radius: 12px; background: white; border-top: 5px solid var(--orange); }
  .uml-panel h3 { font-size: 19px; }
  .uml-chain { display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 4px; margin: 12px 0; font-size: 14px; }
  .uml-node { padding: 4px 6px; border: 1px solid #9eb4c9; border-radius: 5px; background: #f6f9fc; font-weight: 700; }
  .uml-link { color: var(--green); white-space: nowrap; }
  .uml-note { margin-top: 14px; font-size: 17px; color: var(--muted); }
---

<!-- _class: title -->

<div class="logos">
  <img src="images/ofppt.png" alt="Logo OFPPT">
  <img src="images/solicode.png" alt="Logo SoliCode">
</div>

# BIDZONE
## Plateforme de vente aux enchères en ligne

**Publier · Enchérir · Remporter · Vendre**

<div class="identity">
  <p><strong>Réalisé par :</strong> [Nom de l'apprenant]</p>
  <p><strong>Encadré par :</strong> ES-SARRAJ Fouad</p>
</div>

---

## SOMMAIRE

<div class="agenda">
  <div><strong>01</strong> INTRODUCTION</div>
  <div><strong>02</strong> MÉTHODOLOGIE DE TRAVAIL</div>
  <div><strong>03</strong> BRANCHE FONCTIONNELLE</div>
  <div><strong>04</strong> BRANCHE TECHNIQUE</div>
  <div><strong>05</strong> CONCEPTION</div>
  <div><strong>06</strong> RÉALISATION</div>
  <div><strong>07</strong> CONCLUSION</div>
</div>

---

## 01 · INTRODUCTION

### Le constat

La vente classique ne permet pas toujours de trouver facilement le meilleur prix pour un produit. Les vendeurs peuvent avoir du mal à atteindre plusieurs acheteurs, tandis que les acheteurs ne disposent pas toujours d'un moyen simple de comparer les offres.

### La réponse

**BIDZONE** est une plateforme web qui permet aux vendeurs de publier des produits aux enchères et aux acheteurs de proposer leurs prix. À la fin du temps défini, l'offre la plus élevée remporte l'enchère.

---

## BIDZONE · Objectifs du projet

- Permettre aux vendeurs de publier leurs produits facilement.
- Donner aux acheteurs la possibilité de participer aux enchères.
- Afficher le prix actuel et le temps restant pour chaque enchère.
- Identifier automatiquement l'offre la plus élevée à la clôture.
- Faciliter la gestion des produits, des utilisateurs et des enchères.

Le projet vise un **MVP web de vente aux enchères**. Le paiement en ligne réel peut être ajouté dans une version future.

---

## Périmètre du MVP

### Fonctionnalités prévues

- Inscription, connexion et gestion des comptes utilisateurs.
- Gestion des rôles acheteur, vendeur et administrateur.
- Publication et gestion des produits par les vendeurs.
- Définition du prix initial et de la date de fin de l'enchère.
- Consultation des produits et participation aux enchères.
- Affichage du prix actuel et de l'historique des offres.
- Clôture de l'enchère et identification du gagnant.

### Hors périmètre initial

Paiement réel par carte bancaire, application mobile native, livraison intégrée, géolocalisation et intelligence artificielle.

---

## 02 · MÉTHODOLOGIE DE TRAVAIL

### Scrum · organiser le développement

- Product Backlog : User Stories classées par priorité.
- Planification du travail en sprints, du cadrage jusqu'aux tests.
- Revue de sprint pour vérifier les fonctionnalités réalisées.
- Rétrospective pour identifier les points à améliorer.
- Chaque User Story doit respecter ses critères d'acceptation.

Le Sprint 0 est consacré à l'analyse, au cadrage et à la conception. Les sprints suivants permettent de développer les comptes, les produits, les enchères et les fonctionnalités d'administration.

---

## DESIGN THINKING · BIDZONE

<div class="two-col">
  <div>
    <h3>Comprendre avant de coder</h3>
    <p>Les personas permettent de comprendre les besoins des acheteurs et des vendeurs : recherche de bons produits, difficulté à fixer un prix, manque de visibilité et besoin de transparence pendant les enchères.</p>
  </div>
  <div>
    <ol>
      <li><strong>Empathize</strong> · comprendre acheteurs et vendeurs</li>
      <li><strong>Define</strong> · identifier les problèmes de vente et d'achat</li>
      <li><strong>Ideate</strong> · proposer un système d'enchères simple</li>
      <li><strong>Prototype</strong> · concevoir les interfaces principales</li>
      <li><strong>Test</strong> · vérifier et améliorer le parcours utilisateur</li>
    </ol>
  </div>
</div>

---

## 03 · BRANCHE FONCTIONNELLE

### Acteurs et responsabilités

| Acteur | Besoins couverts par le MVP |
|---|---|
| Acheteur | Consulter les produits, participer aux enchères, suivre ses offres et voir les résultats |
| Vendeur | Publier, modifier et gérer ses produits et leurs enchères |
| Administrateur | Gérer les utilisateurs, superviser les produits et contrôler la plateforme |

---

## Parcours fonctionnels principaux

### Publier et participer

Créer un compte vendeur → publier un produit → définir le prix initial et la date de fin → rendre le produit disponible aux acheteurs.

### Enchérir et remporter

Consulter les produits → choisir une enchère active → proposer un prix supérieur à l'offre actuelle → suivre l'évolution des offres → remporter l'enchère si son offre est la plus élevée à la clôture.

### Administrer

Gérer les utilisateurs → superviser les produits publiés → contrôler les enchères et les activités de la plateforme.

---

## Règles métier importantes

- Un utilisateur connecté peut publier un produit selon son rôle.
- Chaque produit mis aux enchères possède un prix initial et une date de fin.
- Une enchère doit être active pour recevoir de nouvelles offres.
- Une nouvelle offre doit être supérieure au prix actuel.
- Le vendeur ne peut pas enchérir sur son propre produit.
- À la clôture, l'offre la plus élevée détermine le gagnant.
- Une enchère terminée ne peut plus recevoir de nouvelles offres.

---

## 04 · BRANCHE TECHNIQUE

### Architecture cible

```text
Navigateur : Blade + Tailwind CSS + JavaScript
                         ↓
              Routes et contrôleurs Laravel
                         ↓
          Form Requests · Services · Policies
                         ↓
                 Modèles Eloquent
                         ↓
                       MySQL
```

Une application web organisée selon l'architecture **MVC** de Laravel, avec une séparation entre les interfaces, la logique métier et les données.

---

## Choix technologiques

| Domaine | Technologies prévues |
|---|---|
| Backend | PHP, Laravel |
| Données | MySQL, migrations |
| Interface | HTML, CSS, Tailwind CSS, JavaScript |
| Authentification et accès | Laravel, rôles et autorisations |
| Versioning | Git et GitHub |

Les contrôleurs gèrent les requêtes, la validation protège les données et les règles d'autorisation limitent les actions selon le rôle de l'utilisateur.

---

## Modèle de données cible

### Les 4 tables principales

- **User :** informations des utilisateurs et leurs rôles.
- **Product :** informations des produits publiés par les vendeurs.
- **Auction :** prix initial, prix actuel, date de début et date de fin.
- **Bid :** montant proposé par un acheteur et date de son offre.

### Tables complémentaires

Catégories, images des produits et autres informations nécessaires à la gestion de la plateforme.

---

## 05 · CONCEPTION · DIAGRAMME DE CLASSE

<div class="uml-grid">
  <div class="uml-panel">
    <h3>Utilisateurs</h3>
    <div class="uml-chain"><span class="uml-node">User</span><span class="uml-link">1 → *</span><span class="uml-node">Product</span></div>
    <div class="uml-chain"><span class="uml-node">User</span><span class="uml-link">1 → *</span><span class="uml-node">Bid</span></div>
  </div>
  <div class="uml-panel">
    <h3>Produits et enchères</h3>
    <div class="uml-chain"><span class="uml-node">Product</span><span class="uml-link">1—1</span><span class="uml-node">Auction</span></div>
    <div class="uml-chain"><span class="uml-node">Auction</span><span class="uml-link">1—*</span><span class="uml-node">Bid</span></div>
    <div class="uml-chain"><span class="uml-node">Category</span><span class="uml-link">1—*</span><span class="uml-node">Product</span></div>
  </div>
  <div class="uml-panel">
    <h3>Participation</h3>
    <div class="uml-chain"><span class="uml-node">User</span><span class="uml-link">1—*</span><span class="uml-node">Bid</span></div>
    <div class="uml-chain"><span class="uml-node">Auction</span><span class="uml-link">1—*</span><span class="uml-node">Bid</span></div>
    <div class="uml-chain"><span class="uml-node">Auction</span><span class="uml-link">→</span><span class="uml-node">Winner</span></div>
  </div>
</div>

<p class="uml-note">Schéma logique du modèle métier : le cœur de BIDZONE repose sur les produits, les enchères et les offres des acheteurs.</p>

---

## Maquette · aperçu de l'interface

<div class="screens">
  <img src="images/bidzone-maquette.png" alt="Maquette BIDZONE">
  <img src="images/bidzone-auction.png" alt="Interface d'une enchère BIDZONE">
  <p>Emplacements réservés aux captures de la maquette : accueil, liste des produits et détail d'une enchère.</p>
</div>

---

## 06 · RÉALISATION

### Organisation du travail

- Analyse du besoin et identification des utilisateurs.
- Définition du périmètre fonctionnel du MVP.
- Préparation des User Stories et du Product Backlog.
- Conception des parcours utilisateurs.
- Préparation du modèle de données et des interfaces.
- Développement progressif des fonctionnalités selon les sprints.

Les éléments de cette section sont à adapter selon les livrables réellement terminés.

---

## État d'avancement

| Domaine | État |
|---|---|
| Analyse, besoin et personas | À confirmer |
| Cadrage et Product Backlog | À confirmer |
| Conception et diagramme de classes | À confirmer |
| Maquettes des interfaces | À confirmer |
| Socle Laravel et base MySQL | À confirmer |
| Authentification et rôles | À confirmer |
| Gestion des produits et enchères | À confirmer |
| Participation et clôture des enchères | À confirmer |

---

## Suite des travaux

1. Finaliser le cadrage et les User Stories.
2. Créer le projet Laravel et configurer la base de données.
3. Développer l'authentification et la gestion des rôles.
4. Ajouter la publication et la gestion des produits.
5. Développer le système d'enchères et de validation des offres.
6. Gérer la clôture des enchères et l'identification du gagnant.
7. Effectuer les tests et améliorer l'interface.

---

## 07 · CONCLUSION

- BIDZONE répond à un besoin : **faciliter l'achat et la vente grâce aux enchères en ligne**.
- Les vendeurs peuvent publier leurs produits avec un prix initial et une durée définie.
- Les acheteurs peuvent proposer des offres et suivre l'évolution des enchères.
- Le gagnant est déterminé par l'offre la plus élevée à la fin de l'enchère.
- Le projet sera développé progressivement, en respectant les étapes de la méthodologie Scrum.

### Une plateforme simple et transparente pour donner le meilleur prix à chaque produit.
