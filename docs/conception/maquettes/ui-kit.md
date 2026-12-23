# UI Kit — BIDZONE

Design adapté du système **Blog des Lauréats / Solicode**, implémenté avec **Tailwind CSS** et **Preline UI**.

## Principes

- Interface moderne et accueillante pour les pages publiques.
- Interface claire et opérationnelle pour les espaces acheteur, vendeur et admin.
- Beaucoup d'espace blanc, bordures fines, ombres discrètes et cartes arrondies.
- Aucune couleur décorative supplémentaire : le bleu Solicode reste la couleur de marque.
- Les couleurs vert, ambre et rouge sont réservées aux statuts.

## Couleurs

| Token | Light | Dark | Usage |
|---|---|---|---|
| Background | `#FFFFFF` | `#0C1220` | Fond de page |
| Foreground | `#172033` | `#EDF1FA` | Texte principal |
| Card | `#FFFFFF` | `#131C2C` | Cartes et panneaux |
| Primary | `#0338AB` | `#648FFF` | Actions principales et navigation active |
| Accent / lien | `#2563EB` | `#648FFF` | Liens et focus |
| Secondary | `#F3F5F9` | `#1C283D` | Surfaces secondaires |
| Muted | `#F5F7FA` | `#151E2E` | Zones discrètes |
| Muted text | `#778196` | `#A0ABC0` | Texte secondaire |
| Border | `#E8EBF1` | `#253149` | Bordures |
| Input border | `#E3E7EF` | `#29364D` | Champs de formulaire |
| Soft blue | `#EEF3FF` | `#1C2A45` | Élément sélectionné |
| Destructive | `#DC2626` | `#F87171` | Suppression et erreurs |

### Statuts

- Succès / gagnant : `#188653`, texte ou fond doux accessible.
- Attention / enchère bientôt terminée : `#C17C25`.
- Erreur / refusé : `#DC2626`.
- En cours : bleu `#2563EB` sur fond `#EEF3FF`.
- À venir : gris sur fond muted.
- Terminée : gris foncé sur fond secondaire.

## Typographie

- **Manrope** : titres publics et logo, gras, tracking serré.
- **DM Sans** : texte courant, navigation et contrôles.
- **Inter** : titres et données des dashboards vendeur et admin.
- Eyebrow : 9–10 px, majuscules, letter-spacing `0.12–0.15em`.
- Hero : `clamp(42px, 5vw, 64px)`, line-height `1.08`.
- Titre de section : environ 27 px.
- Texte courant : 13–14 px, line-height `1.6–1.8`.

## Tailwind CSS

Configuration de référence pour la maquette et le futur projet Laravel :

```js
tailwind.config = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        brand: { DEFAULT: '#0338AB', accent: '#2563EB', soft: '#EEF3FF' },
        ink: '#172033',
        muted: '#778196',
        line: '#E8EBF1'
      },
      fontFamily: {
        sans: ['DM Sans', 'sans-serif'],
        display: ['Manrope', 'sans-serif'],
        workspace: ['Inter', 'sans-serif']
      }
    }
  }
}
```

Dans Laravel, cette configuration sera intégrée au build Tailwind du projet au lieu du CDN utilisé dans la maquette.

## Preline UI

Preline UI fournit les comportements et patterns accessibles, personnalisés avec les tokens BIDZONE :

- Navigation responsive et menu mobile.
- Dropdowns de compte et d'actions.
- Modales de confirmation d'une offre et de suppression d'un produit.
- Tabs du produit : **Description**, **Historique des offres** et **Informations du vendeur**.
- Accordions d'aide et questions fréquentes.
- Toasts et alertes de statut.
- Pagination et composants de formulaire.
- Badges et menus de gestion des enchères.

Règle : utiliser les composants Preline pour le comportement, puis appliquer les couleurs, rayons, bordures et typographies du design system. Ne pas conserver un style Preline générique qui contredit la charte.

## Composants

### Header public

- Sticky, environ 76 px desktop et 64 px mobile.
- Logo à gauche : marque bleue arrondie de 34 px + nom en Manrope.
- Liens : Accueil, Enchères, Catégories, Espace vendeur.
- Recherche, bouton thème et bouton **Se connecter** à droite.

### Boutons

- Primaire : fond `#0338AB`, texte blanc, rayon 8 px, padding environ `11px 16px`.
- Secondaire : fond card, bordure `#E8EBF1`, texte foreground.
- Hover : `translateY(-1px)`, transition `0.2s`.
- Focus visible obligatoire.
- Action d'enchère : bouton clairement identifié **Participer à l'enchère**.

### Cartes

- Rayon 10–12 px, bordure 1 px, padding 16–24 px.
- Carte produit : image, nom, catégorie, prix actuel, nombre d'offres, temps restant et action.
- Carte enchère : prix initial, prix actuel, date de fin, statut et historique des offres.
- Carte vendeur : informations du vendeur et ses produits publiés.
- Hover : `translateY(-3px)` et ombre douce `0 15px 36px rgba(18,35,68,.07)`.

### Formulaires et filtres

- Labels au-dessus des champs, 10–11 px, semibold.
- Inputs et selects : hauteur 40–42 px, rayon 7 px, bordure `#E3E7EF`.
- Filtres par catégorie, prix et statut de l'enchère.
- Champ de recherche par nom du produit.
- Formulaire d'offre avec montant supérieur au prix actuel.
- Formulaire de publication : nom, description, photos, catégorie, prix initial et dates de l'enchère.
- Sur mobile, filtres en une ou deux colonnes.

### Badges

- Tag catégorie : fond muted, rayon 5 px, padding `5px 8px`.
- Statut : À venir, En cours, Terminée, Remportée, Perdue.
- Gagnant : icône trophée/check + texte explicite **Enchère remportée**.
- Enchère bientôt terminée : badge ambre.
- Offre la plus élevée : badge distinctif bleu.

### Sidebar workspace

- Desktop : 220–250 px, sticky, bordure droite.
- Item actif : fond `#EEF3FF`, texte `#0338AB`, rayon 7 px.
- Navigation vendeur : Tableau de bord, Mes produits, Mes enchères, Offres reçues, Profil.
- Navigation admin : Tableau de bord, Utilisateurs, Produits, Enchères, Statistiques.
- Mobile : navigation horizontale défilante.

## Responsive et accessibilité

- Mobile-first, aucun débordement horizontal.
- Cartes produits : 3 colonnes desktop, 2 colonnes tablette, 1 colonne mobile.
- Cibles tactiles d'au moins 40 px pour les actions principales.
- Labels explicites, navigation clavier et focus visible.
- Respect de `prefers-reduced-motion`.
- Le thème sombre modifie fonds, textes, bordures, contrôles et focus.
- Le prix actuel et le temps restant doivent rester faciles à lire sur tous les écrans.
