# Maquettes — Accueil (A/B) et fiche produit — LOT L4

Pages HTML/CSS autonomes, hors build, non déployées. Ouvrables d'un double-clic
(chemins relatifs uniquement). Aucune dépendance, aucun JavaScript, aucune animation.

## Fichiers

- `accueil-a.html` — proposition d'accueil A
- `accueil-b.html` — proposition d'accueil B
- `fiche-produit.html` — fiche produit (Eau de Javel — Action désinfectante)
- `maquettes.css` — feuille partagée (factorisée, liée en relatif)
- `fonts/Inter-Regular.woff2`, `fonts/Inter-SemiBold.woff2` — polices auto-hébergées (fournies par le lead)

## Ce qui distingue A de B (trois lignes)

1. **Bandeau** : A ouvre sur un bandeau plein, texte à gauche et visuel à droite en deux colonnes ;
   B ouvre sur un bandeau compact centré, sans visuel latéral, signature mise en avant.
2. **Réassurance** : A place le bloc de réassurance en bas de page (3 cartes) ; B remonte la
   réassurance en bande sombre juste sous le bandeau, visible dès le premier écran.
3. **Hiérarchie des blocs** : A suit l'ordre bandeau → photo gamme → produits → pourquoi → revendeur →
   réassurance ; B réordonne en bandeau → réassurance → produits → photo gamme → pourquoi → revendeur.

## Recommandation (une ligne)

Recommandation : **B** — la réassurance et les produits remontés au-dessus de la ligne de flottaison
servent mieux une cible mobile 4G qui décide vite, tout en gardant les sept blocs imposés.

## Captures

Les six PNG sont livrés (mobile 360 px + ordinateur 1280 px, deux par maquette), rendus par le lead
à partir des pages servies en local, puis recettés : aucun défilement horizontal, aucun élément
tronqué aux deux largeurs (vérifié par mesure au niveau des éléments).

- `accueil-a-mobile.png`, `accueil-a-desktop.png`
- `accueil-b-mobile.png`, `accueil-b-desktop.png`
- `fiche-produit-mobile.png`, `fiche-produit-desktop.png`

## Hypothèses prises

- **Images (L3 indisponible)** : rectangles gris en pointillé, aux ratios cibles figés par
  `aspect-ratio` (bandeau 4:3, photo de gamme 16:9, vignette/photo produit 1:1, carte 3:2), pour
  éviter tout décalage. Chaque placeholder nomme discrètement sa nature (« Visuel bandeau »,
  « Vignette produit »…).
- **Numéro de téléphone / WhatsApp** : `+237 6 00 00 00 00` et `wa.me/237600000000` sont des
  valeurs provisoires de démonstration, à remplacer par les coordonnées réelles (`site.yml`).
- **Menu mobile** : réalisé en CSS pur (technique case à cocher + label), sans une ligne de JS.
- **Vert WhatsApp** : `#0b6b38` (vert foncé) retenu plutôt que le vert clair de la marque WhatsApp,
  pour tenir le contraste ≥ 4,5:1 du texte blanc.
- **Couleur de gamme orange** : le texte blanc sur orange `#E8761A` n'atteint pas 4,5:1 ; le badge
  « Savon orange » utilise donc un texte foncé sur fond orange. Les gammes bleu et fraise gardent un
  texte blanc (contrastes 7,4:1 et 5,0:1).

## Textes provisoires (à remplacer par le lot L2)

Tous signalés dans les pages par un soulignement pointillé discret (`title="Texte provisoire"`),
et annoncés par le bandeau « maquette » en haut de chaque page. Liste :

- Accueil : phrase de présentation du bandeau, baseline de la gamme, descriptions des 3 vignettes
  produit, 3–4 arguments « Pourquoi Grace Clean », texte du bloc revendeur, zones livrées, délais
  (« 48 h ouvrées »), horaires (« Lun.–sam. 8 h–18 h »), ligne de présentation du pied de page.
- Fiche produit : description courte, mode d'emploi, dosages, précautions, conservation. Les valeurs
  factuelles de contenances, références (sku) et conditionnements cartons proviennent des exemples
  du contrat L1 (§ 1.2) et restent à confirmer par le client (cf. hypothèse H3 du L1).

## Conformité

- Aucun prix affiché (vérifié par `grep`), aucun JavaScript, aucune animation, aucun appel à un
  domaine tiers (seuls `tel:` et `wa.me` sont présents).
- Polices Inter auto-hébergées, 2 graisses (400/600), WOFF2, `font-display: swap`.
- Couleur de gamme réservée aux filets, badges et fonds de pictogrammes — jamais au texte courant.
- Mobile d'abord : media queries en `min-width` uniquement (700 px, 1000 px).
- Contraste ≥ 4,5:1, texte courant ≥ 16 px, zones cliquables ≥ 44 px.
