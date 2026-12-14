# Grace Clean — site vitrine. Règles permanentes du dépôt.

Ce fichier est lu au début de chaque session. Il n'est pas un cahier des charges : il contient les
règles qui ne se discutent plus. Le cahier des charges est dans `docs/cahier-des-charges.pdf`, les
contrats techniques figés dans `docs/contrats/L1-contrats-techniques.md`, et le travail est découpé
en lots dans `docs/lots/`.

## Ce qu'est ce projet

Site vitrine de Grace Clean, fabricant de produits d'entretien à Douala, Cameroun. Sept pages
publiques plus les pages légales, un catalogue produits, deux formulaires. Objectif commercial :
crédibilité, catalogue permanent, génération de contacts WhatsApp et de demandes de devis.

**Phase 1 : pas de boutique en ligne.** Aucun paiement, aucun panier, aucun stock, et **aucun prix
public**. La vente en ligne est une évolution de phase 2 ; le site doit pouvoir l'accueillir sans
refonte, pas l'anticiper en code mort.

## Socle technique — figé, ne pas rediscuter

| Élément | Choix |
| --- | --- |
| Générateur | Astro, génération statique |
| Contenu produits | MDX versionné dans `src/content/products/fr/` |
| Back-office | Decap CMS (`public/admin/`), authentification GitHub via proxy OAuth maison |
| Hébergement | Cloudflare Pages |
| Formulaires | Cloudflare Pages Functions (`functions/api/`) |
| Stockage des demandes | Cloudflare D1, table `requests` |
| Limitation de débit | Cloudflare KV |
| E-mails | MailChannels, isolé derrière `sendMail()` dans `functions/_lib/mail.ts` |
| Statistiques | Plausible ou Umami, sans cookie |
| Carte | image statique cliquable, **pas** de Google Maps embarqué |

## Interdictions

- **Aucune dépendance payante** : thème, extension, service tiers, offre au-delà du gratuit. Tout
  coût de renouvellement non annoncé est un motif de rejet.
- **Aucune police payante.** Polices libres d'usage commercial uniquement (Inter, Poppins, Source
  Sans), auto-hébergées, deux graisses, WOFF2.
- **Aucun prix public en phase 1.** `price_xaf` existe dans le schéma, reste `null`, n'est pas exposé
  dans Decap et n'est lu par aucun composant. `grep -r price_xaf src/components src/pages` doit ne
  rien renvoyer.
- **Aucune bibliothèque d'interface**, aucun framework de composants, aucune bibliothèque
  d'animation. Astro et du CSS écrit à la main.
- **Trois îles JavaScript, pas une quatrième** : filtre du catalogue, validation de formulaire,
  bouton WhatsApp flottant. Toute autre île passe par le lead.
- **Aucun texte en dur dans un composant.** Tout libellé visible passe par `src/i18n/fr.json`.
- **Aucun secret versionné.** Pas de clé, de mot de passe ni de jeton dans un fichier du dépôt.
- **Aucune dépendance nouvelle sans accord du lead**, même gratuite.
- Aucun bonus non demandé. Un ajout non spécifié n'est ni testé ni accepté : c'est un défaut.

## Budget de performance — motif de rejet si dépassé

Plafonds du client : accueil < 1,5 Mo et < 50 requêtes, LCP < 2,5 s en 4G, PageSpeed mobile ≥ 80.
Budgets internes visés, mesurés au premier chargement, cache vide, profil mobile :

| Page | Poids max | Requêtes max |
| --- | --- | --- |
| Accueil | 1 150 Ko | 28 |
| Catalogue (40 produits) | 830 Ko | 26 |
| Fiche produit | 950 Ko | 24 |
| À propos | 730 Ko | 20 |
| Qualité et sécurité | 380 Ko | 16 |
| Devenir revendeur | 400 Ko | 18 |
| Contact | 450 Ko | 18 |
| Pages légales, 404 | 250 Ko | 12 |

Socle commun : HTML gzip ≤ 35 Ko, CSS différé ≤ 25 Ko, JavaScript total ≤ 40 Ko, polices ≤ 90 Ko,
sprite SVG ≤ 15 Ko, favicon ≤ 5 Ko, statistiques ≤ 3 Ko.

Règles qui tiennent ces budgets : images en AVIF avec repli WebP puis JPEG via le composant
`<Image>` d'Astro, `srcset` en 320/640/960/1280, `width` et `height` sur chaque image,
`loading="lazy"` et `decoding="async"` hors du premier écran, `fetchpriority="high"` sur la seule
image LCP, polices auto-hébergées, `Cache-Control: public, max-age=31536000, immutable` sur
`/_astro/*` et les images.

## Conventions de nommage

| Élément | Règle |
| --- | --- |
| Champs de contenu et colonnes de base | anglais, `snake_case` |
| Fichiers, dossiers, slugs, branches | anglais, `kebab-case` |
| Libellés visibles (site, Decap, e-mails, messages d'erreur) | français |
| Encodage et fins de ligne | UTF-8, LF |
| Dates | ISO 8601 (`2026-12-11`, `2026-12-11T20:33:41Z`) |
| Référence de variante | `GC-<GAMME>-<VOLUME><UNITÉ>`, ex. `GC-JAV-1L` |
| Référence de demande | `CT-AAAAMMJJ-XXXX` (contact), `DV-AAAAMMJJ-XXXX` (devis) |
| Locale | `fr` à la racine, sans préfixe ; `en` prévu en phase 2 sous `/en/` |
| Branches | `lot/L6-catalogue-fiche-produit` |
| Messages de commit | `L6: add catalogue filter island` — en anglais, préfixés du lot |

Un `slug` de produit est immuable après publication. S'il doit changer, une redirection 301 est
ajoutée dans `public/_redirects`.

## Frontières entre lots — deux agents ne modifient jamais le même dossier

| Dossier | Propriétaire |
| --- | --- |
| `src/components/`, `src/layouts/`, `src/styles/`, `src/assets/`, `src/pages/` (sauf `api/`), `src/content.config.ts`, `src/i18n/` | Frontend |
| `functions/`, `src/pages/api/skus.json.ts` | Backend |
| `migrations/`, `src/content/products/`, `src/content/taxonomies/`, `src/content/settings/`, `public/admin/` | Données |
| `src/content/pages/`, `docs/` | Documentation |
| `.github/`, `wrangler.toml`, `public/_headers`, `public/_redirects`, `package.json` | DevOps |
| `docs/qa/` | QA |

## Commandes du projet

```bash
npm install              # installer les dépendances
npm run dev              # serveur de développement, http://localhost:4321
npm run build            # build de production dans dist/ — échoue si une règle de schéma est violée
npm run preview          # servir le build localement
npx wrangler pages dev dist   # build + Pages Functions + liaisons D1 et KV en local
npx wrangler d1 migrations apply graceclean --local   # appliquer les migrations en local
npm run check            # astro check : types et contenus
```

Une mesure de poids de page, après `npm run build` :

```bash
du -sh dist/ && find dist -name '*.html' -exec du -h {} \;
```

## Règle de travail

Tout lot se vérifie contre ses critères d'acceptation, pas contre la déclaration de l'agent qui l'a
produit. Un livrable est accepté quand **chaque case du brief est cochée et vérifiée**, une par une,
avec la preuve de la vérification. Le premier critère qui échoue arrête la revue et renvoie le lot en
rejet : le brief est réécrit, le lot relancé.

L'ordre de revue est toujours le même : périmètre d'abord (rien de plus, rien de moins), puis
critères d'acceptation, puis conformité aux contrats figés, puis dette introduite.

Un lot bloqué remonte au lead, jamais à un autre agent.
