# LOT L1 — Contrats techniques figés — Site vitrine Grace Clean

> Modèle de contenu, taxonomies, formulaires, stockage, arborescence, Decap CMS, budget de performance et JSON-LD. Tout ce qui est écrit ici est **figé** : les lots Frontend, Backend, Données et DevOps le consomment tel quel.
> Décisions tranchées par l'architecte : stockage des demandes en **D1**, URL produit canonique au niveau du **produit** (les URL par contenance existent en alias 301), authentification Decap par **proxy OAuth GitHub** en Pages Function.
> 9 hypothèses prises, listées en fin de document. Aucune dépendance payante introduite.

---

## 0. Conventions générales

| Règle | Valeur figée |
| --- | --- |
| Noms de champs, de fichiers, de branches, de clés JSON | anglais, `snake_case` pour les champs de contenu et de base, `kebab-case` pour les fichiers et slugs |
| Libellés visibles (site, Decap, e-mails, erreurs) | français |
| Encodage | UTF-8, LF |
| Dates | ISO 8601 (`2026-12-11`, `2026-12-11T20:33:41Z`) |
| Devise (phase 2 uniquement) | XAF, entier, pas de décimale |
| Identifiant de variante (`sku`) | `GC-<GAMME>-<VOLUME><UNITÉ>`, ex. `GC-JAV-1L`, `GC-SAV-ORA-5L` |
| Locale par défaut | `fr` (servie à la racine, sans préfixe) |
| Locale prévue phase 2 | `en` (servie sous `/en/`) |

---

## 1. Schéma de contenu produit

Un produit = un fichier `src/content/products/fr/<slug>.mdx`. Le front-matter est en YAML, le corps MDX porte uniquement la **description longue optionnelle** (non obligatoire en phase 1).

### 1.1 Couverture des dix blocs imposés au § 5.1

| # | Bloc § 5.1 | Champ(s) du schéma |
| --- | --- | --- |
| 1 | Photo principale + 1 à 3 secondaires | `main_image`, `gallery[]` |
| 2 | Nom commercial et gamme | `name`, `range` |
| 3 | Contenances disponibles et référence | `variants[].volume_l`, `variants[].sku` |
| 4 | Description courte (2–3 phrases) | `short_description` |
| 5 | Usages en pictogrammes | `uses[]` |
| 6 | Mode d'emploi et dosage | `usage_instructions`, `dosage[]` |
| 7 | Précautions d'emploi et conservation | `precautions[]`, `storage` |
| 8 | Conditionnement par carton | `variants[].carton` |
| 9 | Deux boutons d'action | `whatsapp_message` (+ CTA devis générés par le gabarit) |
| 10 | Produits associés | `related[]` |

L'ordre d'affichage sur la fiche produit est **exactement** celui du tableau ci-dessus. Le lot Frontend ne le réordonne pas.

### 1.2 Front-matter — contrat exact

```yaml
# src/content/products/fr/eau-de-javel.mdx
slug: eau-de-javel                 # string, requis, unique, kebab-case, immuable une fois publié
name: "Eau de Javel — Action désinfectante"   # string, requis, 3–80 car.
range: desinfectants               # enum (voir § 2.2), requis
category: desinfectants            # enum (voir § 2.1), requis
scent: null                        # enum: orange | fraise | null — requis (null autorisé)
order: 10                          # integer, requis, tri croissant dans le catalogue
featured: true                     # boolean, requis — remonte le produit sur l'accueil (max 6)
status: published                  # enum: published | draft — requis, defaut draft

short_description: >               # string, requis, 120–320 car., 2–3 phrases
  Désinfectant concentré pour sanitaires, sols et linge blanc. Élimine les odeurs
  et assainit les surfaces en usage domestique comme professionnel.

uses:                              # array<enum>, requis, 1–4 éléments, ordre libre
  - sanitaires                     # enum: vaisselle | linge | sols | sanitaires
  - sols
  - linge

usage_instructions: >              # string, requis, 200–800 car.
  Diluer avant usage. Ne jamais appliquer pur sur une surface colorée.
dosage:                            # array<object>, requis, 1–6 éléments
  - use: sols                      # enum identique à uses
    ratio: "1 bouchon pour 5 L d'eau"   # string, requis, 5–80 car.
  - use: linge
    ratio: "1/2 bouchon pour 10 L d'eau"

precautions:                       # array<string>, requis, 1–8 éléments, 10–160 car. chacun
  - "Ne jamais mélanger avec un autre produit d'entretien."
  - "Tenir hors de portée des enfants."
storage: >                         # string, requis, 20–240 car.
  À conserver à l'abri de la lumière et de la chaleur, bouchon fermé.

variants:                          # array<object>, requis, 1–6 éléments, voir § 1.3
  - sku: GC-JAV-1L
    volume_l: 1
    label: "1 L"
    carton:
      units: 12
      dimensions_cm: "30 x 22 x 26"
      weight_kg: 12.6
    available: true
    price_xaf: null                # phase 2 — jamais rendu en phase 1 (voir § 1.4)
  - sku: GC-JAV-5L
    volume_l: 5
    label: "5 L"
    carton: { units: 4, dimensions_cm: "33 x 24 x 34", weight_kg: 20.8 }
    available: true
    price_xaf: null

main_image:                        # object, requis
  src: ./images/eau-de-javel-1l.jpg      # chemin relatif au dossier du produit
  alt: "Bouteille d'eau de Javel Grace Clean de 1 litre sur fond blanc"  # requis, 10–125 car.
gallery:                           # array<object>, optionnel, 0–3 éléments, même forme
  - src: ./images/eau-de-javel-carton.jpg
    alt: "Carton de 12 bouteilles d'eau de Javel Grace Clean"

whatsapp_message: >                # string, optionnel, ≤ 180 car.
  Bonjour Grace Clean, je souhaite commander de l'Eau de Javel.
                                   # si absent : généré à partir de `name` par le gabarit

related:                           # array<slug>, optionnel, 0–4 éléments, slugs existants
  - savon-liquide-orange
  - savon-liquide-fraise

seo_title: "Eau de Javel désinfectante 1L et 5L — Grace Clean Douala"   # string, optionnel, ≤ 60 car.
seo_description: >                 # string, optionnel, ≤ 155 car.
  Eau de Javel Grace Clean en 1 L et 5 L, fabriquée à Douala. Vente aux
  grossistes, boutiques et professionnels. Devis sous 48 h.

updated: 2026-12-11                # date, requis, mis à jour automatiquement par Decap
```

### 1.3 Règles de validation du schéma (collection Astro, `src/content.config.ts`)

Le lot Frontend implémente ces règles telles quelles. Le build **échoue** si l'une d'elles n'est pas respectée.

| Règle | Comportement si violée |
| --- | --- |
| `slug` unique dans la collection, `^[a-z0-9]+(-[a-z0-9]+)*$` | build en erreur |
| `variants` non vide, `sku` unique **dans tout le site** | build en erreur |
| `variants[].volume_l` > 0, number, une seule variante par valeur de `volume_l` | build en erreur |
| `carton.units` entier ≥ 1 ; `weight_kg` number > 0 ; `dimensions_cm` au format `L x l x H` | build en erreur |
| `uses[]` ⊂ {vaisselle, linge, sols, sanitaires} | build en erreur |
| `dosage[].use` ∈ `uses` du même produit | build en erreur |
| `main_image.alt` non vide | build en erreur (règle d'accessibilité § 10 du CDC) |
| `related[]` pointe vers des `slug` existants et jamais vers soi-même | build en erreur |
| `related[]` est **non réciproque** : A peut citer B sans que B cite A | — |
| `seo_title` absent | généré : `{name} — Grace Clean` |
| `seo_description` absent | généré : 155 premiers caractères de `short_description` |
| `status: draft` | produit exclu du build, du sitemap et des filtres |

### 1.4 Prix — porte ouverte phase 2, fermée en phase 1

`price_xaf` existe dans le schéma, est **nullable**, et n'est **jamais** rendu en phase 1 : aucun composant ne le lit, aucune API ne l'expose, le champ n'est pas exposé dans Decap (§ 6). Critère de recette du lot Frontend : `grep -r price_xaf src/components src/pages` ne renvoie rien.

---

## 2. Taxonomies

### 2.1 Catégories (filtre principal du catalogue)

Fichier unique `src/content/taxonomies/categories.yml`. Le filtre du catalogue est **généré depuis ce fichier**, jamais codé en dur.

```yaml
- id: desinfectants          # string, requis, kebab-case, immuable
  label: "Désinfectants"     # string, requis, affiché
  color: "#1B4F9C"           # hex, requis, contraste ≥ 4.5:1 sur blanc
  order: 10                  # integer, requis
- id: savons-liquides
  label: "Savons liquides"
  color: "#E8761A"
  order: 20
```

### 2.2 Gammes (couleur d'habillage de la fiche)

Fichier `src/content/taxonomies/ranges.yml`, même forme, plus un `category` parent.

| `id` | `label` | `color` | `category` |
| --- | --- | --- | --- |
| `desinfectants` | Désinfection | `#1B4F9C` (bleu) | `desinfectants` |
| `savons-orange` | Savon orange | `#E8761A` (orange) | `savons-liquides` |
| `savons-fraise` | Savon fraise | `#C8325C` (rouge-rose) | `savons-liquides` |

La couleur de gamme n'est utilisée que pour un filet, un fond de pictogramme ou un badge : **jamais** pour du texte courant ni pour un fond de bloc de texte (§ 10 accessibilité du CDC).

### 2.3 Ajout d'une catégorie ou d'une gamme par le client, sans développeur

Decap expose les deux fichiers en collection de type `file`/`list` (§ 6.3). Le client ajoute une ligne avec libellé, couleur (sélecteur de couleur) et ordre, puis publie. Le build régénère le filtre et les pages. **Règles figées** :

1. Supprimer une catégorie encore référencée par un produit **échoue au build** avec le message `Catégorie "<id>" encore utilisée par N produit(s)`.
2. L'`id` n'est pas éditable depuis Decap une fois créé (champ en lecture seule après création) : il sert de clé de filtre et d'URL.
3. Pas de sous-catégories. Un seul niveau, décision figée.

### 2.4 Contenances — valeurs du filtre

Le filtre « contenance » n'a **pas** de taxonomie propre : il est dérivé à la volée de l'union des `variants[].volume_l` de tous les produits publiés, trié croissant, formaté via `variants[].label`. Ajouter une contenance 20 L à un produit la fait apparaître dans le filtre sans aucune autre action. Un produit est retenu par le filtre `volume_l = 5` s'il possède **au moins une** variante `volume_l: 5` avec `available: true`.

---

## 3. Contrats des deux formulaires

Deux endpoints distincts, deux tables de stockage logiques, deux accusés de réception. Aucun champ commun n'est partagé entre les deux contrats.

### 3.1 Règles communes

| Point | Contrat |
| --- | --- |
| Méthode et format | `POST`, `Content-Type: application/json`, corps UTF-8 ≤ 16 Ko |
| Réponse succès | `200`, `{ "ok": true, "reference": "CT-20261211-A7F3" }` |
| Réponse erreur | `{ "ok": false, "error": { "code": string, "message": string, "fields": { "<champ>": "<message FR>" } } }` |
| Validation | côté client (UX) **et** côté serveur (autorité). Le serveur ne fait jamais confiance au client. |
| Normalisation serveur | `trim` sur toutes les chaînes, e-mail en minuscules, téléphone réduit à `+` et chiffres |
| Journalisation | aucune donnée personnelle dans les logs : seuls `reference`, `type`, `status`, horodatage |
| Rétention | 24 mois, puis purge (§ 4.4) |

Codes d'erreur figés :

| HTTP | `code` | Quand |
| --- | --- | --- |
| 400 | `invalid_json` | corps illisible |
| 422 | `validation_failed` | au moins un champ invalide ; `fields` est rempli |
| 429 | `rate_limited` | plus de 3 envois par IP et par heure, ou 10 par jour |
| 202 | `spam_suspected` | honeypot rempli ou délai < 3 s — **réponse identique au succès côté visiteur**, rien n'est stocké ni envoyé |
| 500 | `storage_failed` | écriture D1 impossible |
| 502 | `mail_failed` | e-mail non parti alors que la demande est stockée |
| 503 | `service_unavailable` | dépendance indisponible |

Règle d'ordre d'exécution, figée : **on écrit d'abord en base, on envoie l'e-mail ensuite.** Si l'e-mail échoue, la demande existe déjà en administration et la réponse reste `200` avec `"mail": false` dans le corps. Une demande perdue est inacceptable (§ 9 du CDC) ; un e-mail en retard ne l'est pas.

### 3.2 Anti-spam sans captcha

Quatre couches, toutes gratuites, aucune n'exige d'interaction du visiteur :

1. **Honeypot** : champ `company_website`, masqué en CSS (`position:absolute;left:-9999px`), `tabindex="-1"`, `autocomplete="off"`. Rempli ⇒ `202 spam_suspected`.
2. **Délai minimal** : champ `form_rendered_at` (timestamp ms injecté au rendu du formulaire côté client). `now - form_rendered_at < 3000 ms` ou `> 86 400 000 ms` ⇒ `202 spam_suspected`.
3. **Limitation de débit** : clé `rate:<sha256(ip)>:<yyyymmddhh>` dans **KV**, TTL 1 h. 3 envois/heure, 10/jour par IP. Dépassement ⇒ `429`.
4. **Contrôle de contenu** : refus si le champ `message` contient plus de 2 URL, ou si `name` contient `http`. ⇒ `202 spam_suspected`.

Pas de Turnstile, pas de reCAPTCHA en phase 1. Si le volume de spam dépasse 5 messages/semaine après mise en ligne, Cloudflare Turnstile (gratuit) est le plan B, ajouté en une demi-journée sans changer le contrat : un champ `turnstile_token` optionnel est déjà toléré par le validateur.

### 3.3 Formulaire « Contact » — `POST /api/contact`

| Champ | Type | Obligatoire | Validation | Message d'erreur (FR) |
| --- | --- | --- | --- | --- |
| `name` | string | oui | 2–80 car. | « Indiquez votre nom. » |
| `phone` | string | oui | `^\+?[0-9\s]{8,20}$` après normalisation | « Indiquez un numéro de téléphone valide, par exemple +237 6 XX XX XX XX. » |
| `email` | string | non | RFC 5322 simplifié, ≤ 160 car. | « Cette adresse e-mail ne semble pas valide. » |
| `city` | string | non | 2–60 car. | « Ville invalide. » |
| `subject` | enum | oui | `information` \| `commande` \| `partenariat` \| `autre` | « Choisissez un objet. » |
| `message` | string | oui | 10–2000 car. | « Votre message doit faire au moins 10 caractères. » |
| `consent` | boolean | oui | doit valoir `true` | « Vous devez accepter que nous utilisions vos coordonnées pour vous répondre. » |
| `company_website` | string | non | honeypot, doit être vide | — (jamais affiché) |
| `form_rendered_at` | integer | oui | timestamp ms | « Formulaire expiré, rechargez la page. » |

Charge utile :

```json
{
  "name": "Awa Ndong",
  "phone": "+237 6 99 00 11 22",
  "email": "awa@example.cm",
  "city": "Douala",
  "subject": "commande",
  "message": "Bonjour, je cherche de l'eau de javel en 5 L pour ma boutique.",
  "consent": true,
  "company_website": "",
  "form_rendered_at": 1765485221000
}
```

Réponse `200` :

```json
{ "ok": true, "reference": "CT-20261211-A7F3", "mail": true }
```

Réponse `422` :

```json
{
  "ok": false,
  "error": {
    "code": "validation_failed",
    "message": "Certains champs sont incomplets.",
    "fields": {
      "phone": "Indiquez un numéro de téléphone valide, par exemple +237 6 XX XX XX XX.",
      "consent": "Vous devez accepter que nous utilisions vos coordonnées pour vous répondre."
    }
  }
}
```

### 3.4 Formulaire « Demande de devis grossiste » — `POST /api/quote`

| Champ | Type | Obligatoire | Validation | Message d'erreur (FR) |
| --- | --- | --- | --- | --- |
| `name` | string | oui | 2–80 car. | « Indiquez votre nom. » |
| `company` | string | oui | 2–120 car. | « Indiquez le nom de votre entreprise. » |
| `business_type` | enum | oui | `grossiste` \| `boutique` \| `marche` \| `institution` \| `autre` | « Précisez votre type d'activité. » |
| `city` | string | oui | 2–60 car. | « Indiquez votre ville. » |
| `phone` | string | oui | identique à Contact | « Indiquez un numéro de téléphone valide, par exemple +237 6 XX XX XX XX. » |
| `whatsapp_same` | boolean | oui | — | — |
| `whatsapp` | string | si `whatsapp_same=false` | identique à `phone` | « Indiquez votre numéro WhatsApp. » |
| `email` | string | non | identique à Contact | « Cette adresse e-mail ne semble pas valide. » |
| `items` | array | oui | 1–20 éléments | « Sélectionnez au moins un produit. » |
| `items[].sku` | string | oui | doit exister dans le catalogue publié | « Référence inconnue : {sku}. » |
| `items[].quantity` | integer | oui | 1–10 000 | « Quantité invalide pour {sku}. » |
| `items[].unit` | enum | oui | `carton` \| `unite` | « Unité invalide pour {sku}. » |
| `delivery_needed` | boolean | oui | — | — |
| `message` | string | non | ≤ 2000 car. | « Message trop long (2000 caractères maximum). » |
| `consent` | boolean | oui | doit valoir `true` | « Vous devez accepter que nous utilisions vos coordonnées pour vous répondre. » |
| `company_website` | string | non | honeypot | — |
| `form_rendered_at` | integer | oui | timestamp ms | « Formulaire expiré, rechargez la page. » |

La liste des `sku` sélectionnables est générée au build dans `/api/skus.json` (statique, ≤ 4 Ko, voir § 7) ; la fonction serverless la relit à l'exécution depuis le même fichier pour valider.

Charge utile :

```json
{
  "name": "Paul Mbarga",
  "company": "Établissement Mbarga & Fils",
  "business_type": "grossiste",
  "city": "Yaoundé",
  "phone": "+237 6 77 88 99 00",
  "whatsapp_same": true,
  "whatsapp": null,
  "email": "contact@mbarga.cm",
  "items": [
    { "sku": "GC-JAV-5L", "quantity": 40, "unit": "carton" },
    { "sku": "GC-SAV-ORA-1L", "quantity": 15, "unit": "carton" }
  ],
  "delivery_needed": true,
  "message": "Livraison souhaitée avant fin du mois.",
  "consent": true,
  "company_website": "",
  "form_rendered_at": 1765485221000
}
```

Réponse `200` : `{ "ok": true, "reference": "DV-20261211-B2K9", "mail": true }`

### 3.5 Format des références

`<PREFIXE>-<AAAAMMJJ>-<4 car. base32 aléatoires>` : `CT-` pour un contact, `DV-` pour un devis. Généré côté serveur, affiché au visiteur, repris dans l'objet de l'e-mail et en clé fonctionnelle en base.

### 3.6 Accusé de réception automatique au visiteur

Envoyé **uniquement** si `email` est renseigné et valide. Un visiteur sans e-mail reçoit la confirmation à l'écran avec sa référence, rien d'autre : pas de SMS, pas de message WhatsApp automatique en phase 1.

| Paramètre | Contact | Devis grossiste |
| --- | --- | --- |
| Expéditeur | `Grace Clean <contact@graceclean.com>` | `Grace Clean <commercial@graceclean.com>` |
| `Reply-To` | `contact@graceclean.com` | `commercial@graceclean.com` |
| Objet | `Votre message a bien été reçu — réf. CT-20261211-A7F3` | `Votre demande de devis — réf. DV-20261211-B2K9` |
| Délai annoncé | « sous 48 h ouvrées » | « sous 48 h ouvrées » (§ 4.6 du CDC) |

Corps (texte brut + HTML équivalent, ≤ 20 Ko, aucune image distante, un seul lien vers le site) :

```
Bonjour {name},

Nous avons bien reçu votre {message|demande de devis} du {date} sous la référence {reference}.
Notre équipe vous répond sous 48 h ouvrées.

Récapitulatif :
{récapitulatif des champs saisis, sans le consentement ni les champs techniques}

Pour une réponse plus rapide, écrivez-nous sur WhatsApp : {lien wa.me}

Grace Clean — La propreté, notre priorité
Douala, Cameroun — {téléphone} — {site}
```

La notification interne part vers `contact@` (contact) et `commercial@` (devis), avec `Reply-To` positionné sur l'adresse du visiteur quand elle existe, afin qu'un simple « Répondre » parte au bon endroit.

### 3.7 Service d'envoi

Deux adresses d'envoi possibles, aucune payante au volume attendu : **MailChannels via Cloudflare Workers** (gratuit, pas de compte tiers) en premier choix, **Resend** (3 000 e-mails/mois gratuits) en repli. Le code appelle une fonction interne `sendMail(payload)` isolée dans `functions/_lib/mail.ts` : changer de fournisseur ne touche aucun autre fichier. Décision figée pour le lot Backend : implémenter MailChannels, garder l'interface `sendMail` stable.

---

## 4. Contrat du stockage des demandes

### 4.1 Décision : D1, pas KV

**D1** (SQLite managé, offre gratuite Cloudflare) est retenu : les demandes doivent être listées par date, filtrées par type et marquées comme traitées, ce qu'un magasin clé-valeur ne sait pas faire sans réindexation manuelle. KV reste utilisé, mais uniquement pour les compteurs de limitation de débit (§ 3.2), qui sont éphémères et sans requête.

### 4.2 Schéma

```sql
CREATE TABLE requests (
  id            TEXT PRIMARY KEY,              -- uuid v4
  reference     TEXT NOT NULL UNIQUE,          -- CT-20261211-A7F3
  type          TEXT NOT NULL CHECK (type IN ('contact','quote')),
  created_at    TEXT NOT NULL,                 -- ISO 8601 UTC
  status        TEXT NOT NULL DEFAULT 'new'
                CHECK (status IN ('new','in_progress','done','spam')),
  name          TEXT NOT NULL,
  company       TEXT,                          -- NULL pour un contact
  business_type TEXT,                          -- NULL pour un contact
  city          TEXT,
  phone         TEXT NOT NULL,
  whatsapp      TEXT,
  email         TEXT,
  subject       TEXT,                          -- contact uniquement
  message       TEXT,
  delivery_needed INTEGER,                     -- 0/1, devis uniquement
  items_json    TEXT,                          -- JSON brut de items[], devis uniquement
  mail_sent     INTEGER NOT NULL DEFAULT 0,    -- 0/1
  ip_hash       TEXT NOT NULL,                 -- sha256(ip + PEPPER), jamais l'IP en clair
  user_agent    TEXT,
  purge_after   TEXT NOT NULL                  -- created_at + 24 mois
);

CREATE INDEX idx_requests_created ON requests (created_at DESC);
CREATE INDEX idx_requests_type_status ON requests (type, status, created_at DESC);
CREATE INDEX idx_requests_purge ON requests (purge_after);
```

Une seule table : les deux formulaires partagent le cycle de vie « reçue → traitée », et deux tables obligeraient l'écran d'administration à faire une union pour la seule vue qui compte, la liste chronologique.

### 4.3 Consultation par le client

Phase 1, décision figée : **pas d'écran d'administration sur mesure**. Le client consulte les demandes de deux façons, toutes deux sans développeur :

1. **E-mail** : chaque demande arrive sur `contact@` ou `commercial@` avec sa référence. C'est le canal principal.
2. **Page `/admin/demandes`** : page protégée par Cloudflare Access (gratuit jusqu'à 50 utilisateurs), rendue par une Pages Function qui liste les 100 dernières demandes (référence, date, type, nom, ville, téléphone cliquable, statut) avec filtre `type`, filtre `status`, recherche par référence, et un bouton « Marquer traitée » (`POST /api/requests/<reference>/status`). Export CSV de la sélection courante.

Ce point vaut **un demi-lot Backend** et doit apparaître explicitement dans le découpage : il n'est pas gratuit, mais il est exigé par le § 9 du CDC (« conservé dans l'administration du site, afin qu'aucune demande ne soit perdue »). L'alternative abandonnée — stockage seul, sans écran de lecture — ne satisfait pas la recette.

### 4.4 Purge

Tâche planifiée Cloudflare (Cron Trigger, gratuit) chaque 1er du mois : `DELETE FROM requests WHERE purge_after < datetime('now')`. Rétention 24 mois, annoncée dans la politique de confidentialité.

---

## 5. Arborescence du projet et URL

### 5.1 Arborescence figée

```
graceclean-site/
├── .github/workflows/              # L5 DevOps — vide en L1
├── public/
│   ├── admin/
│   │   ├── index.html              # point d'entrée Decap CMS
│   │   └── config.yml              # configuration Decap (§ 6)
│   ├── favicon.svg
│   ├── favicon-32.png
│   ├── apple-touch-icon.png
│   ├── og/                         # visuels de partage générés (1200x630)
│   ├── robots.txt                  # généré au build
│   └── _headers                    # en-têtes Cloudflare Pages (cache, sécurité)
├── src/
│   ├── content/
│   │   ├── products/
│   │   │   └── fr/                 # <slug>.mdx — une fiche produit par fichier
│   │   │       └── images/         # photos sources, non optimisées
│   │   ├── pages/
│   │   │   └── fr/                 # textes éditables : about.md, quality.md,
│   │   │                           # wholesale.md, legal.md, privacy.md
│   │   ├── taxonomies/
│   │   │   ├── categories.yml
│   │   │   └── ranges.yml
│   │   └── settings/
│   │       └── site.yml            # coordonnées, horaires, WhatsApp, réseaux, bandeau
│   ├── content.config.ts           # schémas Zod — contrat § 1.3
│   ├── components/                 # L2 Frontend
│   ├── layouts/                    # L2 Frontend
│   ├── pages/
│   │   ├── index.astro
│   │   ├── produits/
│   │   │   ├── index.astro         # catalogue
│   │   │   └── [slug].astro        # fiche produit
│   │   ├── a-propos.astro
│   │   ├── qualite.astro
│   │   ├── grossistes.astro
│   │   ├── contact.astro
│   │   ├── mentions-legales.astro
│   │   ├── confidentialite.astro
│   │   ├── 404.astro
│   │   └── api/skus.json.ts        # généré au build, consommé par /api/quote
│   ├── i18n/
│   │   ├── fr.json                 # libellés d'interface — seul fichier rempli en phase 1
│   │   └── en.json                 # présent, vide, non routé
│   ├── styles/
│   └── assets/                     # logo, pictogrammes d'usage (SVG)
├── functions/                      # Cloudflare Pages Functions
│   ├── api/
│   │   ├── contact.ts
│   │   ├── quote.ts
│   │   └── requests/[reference]/status.ts
│   ├── admin/demandes.ts           # écran de lecture (§ 4.3)
│   ├── oauth/
│   │   ├── index.ts                # proxy OAuth GitHub pour Decap
│   │   └── callback.ts
│   └── _lib/
│       ├── mail.ts
│       ├── validate.ts
│       ├── ratelimit.ts
│       └── db.ts
├── migrations/
│   └── 0001_create_requests.sql
├── astro.config.mjs
├── wrangler.toml                   # liaisons D1 + KV
├── package.json
└── README.md
```

Frontière entre lots, figée : le lot Frontend ne touche pas `functions/` ni `migrations/`. Le lot Backend ne touche pas `src/components/`, `src/layouts/`, `src/pages/` (sauf `api/skus.json.ts`). Le lot Données possède `migrations/`. Le lot DevOps possède `.github/`, `wrangler.toml`, `public/_headers`.

### 5.2 Internationalisation — prévue, non implémentée

`astro.config.mjs` déclare `i18n: { defaultLocale: 'fr', locales: ['fr'], routing: { prefixDefaultLocale: false } }`. Le contenu est déjà rangé sous `fr/`, les libellés déjà sortis dans `src/i18n/fr.json`. Passer en phase 2 revient à ajouter `'en'` à `locales`, remplir `en.json` et créer `src/content/products/en/`. **Aucun texte en dur dans un composant** : c'est un critère de recette du lot Frontend.

### 5.3 URL et génération des slugs

| Page | URL |
| --- | --- |
| Accueil | `/` |
| Catalogue | `/produits/` |
| Catalogue filtré | `/produits/?categorie=savons-liquides&contenance=5` (état en query, pas de page générée) |
| Fiche produit | `/produits/<slug>/` |
| Alias par contenance | `/produits/<slug>-<volume><unité>/` → **301** vers `/produits/<slug>/#ref-<sku>` |
| À propos | `/a-propos/` |
| Qualité et sécurité | `/qualite/` |
| Devenir revendeur | `/grossistes/` |
| Contact | `/contact/` |
| Mentions légales | `/mentions-legales/` |
| Confidentialité | `/confidentialite/` |
| 404 | `/404` |

**Décision tranchée** : le CDC cite `/produits/eau-de-javel-1l` en exemple, mais un produit porte plusieurs contenances ; générer une page par contenance dupliquerait le contenu et diviserait le référencement. La page canonique est donc au niveau du produit, et chaque variante garde son URL en alias 301 (`public/_redirects`, généré au build depuis les variantes). L'exemple du CDC continue de fonctionner, sans contenu dupliqué.

Génération du slug : saisi par le client dans Decap, pré-rempli depuis `name` par translittération ASCII, minuscules, espaces et ponctuation → `-`, tirets consécutifs réduits, tirets de bord supprimés. Immuable après première publication : Decap affiche le champ en lecture seule une fois `status: published`. Si un slug doit malgré tout changer, une ligne de redirection 301 est ajoutée à la main dans `public/_redirects` — procédure décrite dans le guide d'utilisation.

---

## 6. Contrat Decap CMS

`public/admin/config.yml`. Authentification : `backend: github` via le proxy OAuth maison (`functions/oauth/`), gratuit, aucun service tiers. Le client se connecte avec un compte GitHub nominatif ayant accès en écriture au dépôt. `editorial_workflow` **désactivé** en phase 1 : le client publie directement, l'objectif « ajouter un produit en moins de 15 minutes depuis son téléphone » ne supporte pas une étape de validation.

### 6.1 Collection « Produits » (`products`)

| Libellé Decap (FR) | Champ | Widget | Éditable |
| --- | --- | --- | --- |
| Nom commercial | `name` | string | oui |
| Adresse de la page | `slug` | string | à la création uniquement |
| Catégorie | `category` | relation → `categories.yml` | oui |
| Gamme | `range` | relation → `ranges.yml` | oui |
| Parfum | `scent` | select (orange, fraise, aucun) | oui |
| Mettre en avant sur l'accueil | `featured` | boolean | oui |
| Ordre d'affichage | `order` | number | oui |
| Statut | `status` | select (Publié, Brouillon) | oui |
| Description courte | `short_description` | text, 120–320 car. avec compteur | oui |
| Usages | `uses` | select multiple (Vaisselle, Linge, Sols, Sanitaires) | oui |
| Mode d'emploi | `usage_instructions` | text | oui |
| Dosage | `dosage` | list (Usage, Dose) | oui |
| Précautions | `precautions` | list de string | oui |
| Conservation | `storage` | text | oui |
| Contenances | `variants` | list, voir § 6.2 | oui |
| Photo principale | `main_image.src` | image | oui |
| Texte alternatif de la photo | `main_image.alt` | string, **requis** | oui |
| Autres photos (3 max) | `gallery` | list (image + texte alternatif requis) | oui |
| Message WhatsApp pré-rempli | `whatsapp_message` | string, optionnel | oui |
| Produits associés | `related` | relation multiple → produits | oui |
| Titre pour Google | `seo_title` | string, 60 car. max avec compteur | oui |
| Description pour Google | `seo_description` | text, 155 car. max avec compteur | oui |

### 6.2 Sous-fiche « Contenance » (`variants`)

Libellés : Référence (`sku`), Volume en litres (`volume_l`), Libellé affiché (`label`), Unités par carton (`carton.units`), Dimensions du carton (`carton.dimensions_cm`), Poids du carton en kg (`carton.weight_kg`), Disponible (`available`). `price_xaf` **n'est pas exposé** en phase 1.

Chaque champ porte un `hint` en français, par exemple pour `sku` : « Référence imprimée sur l'étiquette, par exemple GC-JAV-5L. Elle ne doit jamais être réutilisée pour un autre produit. »

### 6.3 Autres collections

| Collection | Type | Ce que le client modifie | Ce qu'il ne peut pas modifier |
| --- | --- | --- | --- |
| Catégories | `file` → `categories.yml` | libellé, couleur, ordre ; ajouter une catégorie | l'`id` d'une catégorie existante ; supprimer une catégorie utilisée |
| Gammes | `file` → `ranges.yml` | libellé, couleur, ordre, catégorie parente | l'`id` existant |
| Pages de texte | `folder` → `src/content/pages/fr/` | titre, corps (éditeur riche), titre et description pour Google | l'adresse de la page, la structure du gabarit |
| Réglages du site | `file` → `site.yml` | téléphones, WhatsApp, e-mails, adresse, horaires, zones livrées, réseaux sociaux, bandeau d'annonce (texte, lien, actif) | les clés techniques |

Hors de portée du client, par construction : gabarits, composants, couleurs de marque, structure des URL, code, tout ce qui vit hors des quatre collections ci-dessus.

### 6.4 Média

`media_folder: src/content/products/fr/images`, `public_folder` géré par Astro. Les images téléversées depuis Decap sont **sources** : l'optimisation (WebP/AVIF, tailles) se fait au build. Decap refuse un fichier > 5 Mo et affiche « Photo trop lourde : prenez-la depuis l'appareil photo du téléphone en qualité normale. »

### 6.5 Les 15 minutes, étape par étape

Nouveau produit → Nom → Catégorie → Gamme → Description courte → Usages (cases) → Mode d'emploi → Dosage (2 lignes) → Précautions (2 lignes) → Conservation → Contenances (1 à 3 blocs) → Photo + texte alternatif → Publier. Treize champs obligatoires, aucun champ libre technique. Le déploiement Cloudflare Pages suit en 1 à 2 minutes. **Critère de recette du lot DevOps** : chronométrer l'opération sur un téléphone Android, en 4G.

---

## 7. Budget de performance par page

Plafonds du § 10 du CDC : accueil < 1,5 Mo, < 50 requêtes, LCP < 2,5 s en 4G, PageSpeed mobile ≥ 80. Les budgets ci-dessous sont **des maxima mesurés au premier chargement, cache vide, profil mobile**, et sont vérifiés en recette. Dépasser un budget est un motif de rejet de lot.

### 7.1 Socle commun (compté une fois, présent sur toutes les pages)

| Poste | Poids max | Requêtes |
| --- | --- | --- |
| Document HTML (gzip) | 35 Ko | 1 |
| CSS critique en ligne | 0 (inclus dans le HTML) | 0 |
| CSS différé | 25 Ko | 1 |
| JavaScript total (toutes îles confondues) | 40 Ko | 2 |
| Polices (Inter ou équivalent, 2 graisses, WOFF2, auto-hébergées, `font-display: swap`) | 90 Ko | 2 |
| Logo + pictogrammes (sprite SVG) | 15 Ko | 1 |
| Favicon | 5 Ko | 1 |
| Statistiques (Plausible ou Umami, sans cookie) | 3 Ko | 1 |
| **Sous-total socle** | **213 Ko** | **9** |

### 7.2 Par page

| Page | Images max | Poids total max | Requêtes max | Observations |
| --- | --- | --- | --- | --- |
| Accueil | 900 Ko | **1 150 Ko** | **28** | 1 visuel de bandeau ≤ 220 Ko + 6 vignettes ≤ 90 Ko + 1 image statique de carte ≤ 80 Ko |
| Catalogue (40 produits) | 600 Ko | **830 Ko** | **26** | 12 vignettes chargées immédiatement (≤ 50 Ko l'unité), le reste en chargement différé |
| Fiche produit | 700 Ko | **950 Ko** | **24** | photo principale ≤ 260 Ko, 3 secondaires en différé ≤ 120 Ko l'unité |
| À propos | 500 Ko | **730 Ko** | **20** | 4 photos d'atelier max |
| Qualité et sécurité | 150 Ko | **380 Ko** | **16** | pictogrammes + texte |
| Devenir revendeur | 150 Ko | **400 Ko** | **18** | formulaire devis inclus (+ 6 Ko JS) |
| Contact | 200 Ko | **450 Ko** | **18** | image statique de carte ≤ 120 Ko, formulaire contact |
| Pages légales, 404 | 20 Ko | **250 Ko** | **12** | |

Marge volontaire de 23 % sur l'accueil (1 150 Ko contre 1 500 autorisés) : elle absorbe une photo de bandeau mal compressée livrée par le client sans faire tomber la recette.

### 7.3 Règles qui tiennent ces budgets

1. Images servies en **AVIF**, repli **WebP**, repli **JPEG**, via `<picture>` et le composant `<Image>` d'Astro, `srcset` aux largeurs 320/640/960/1280.
2. `loading="lazy"` et `decoding="async"` sur **toute** image hors du premier écran ; `fetchpriority="high"` sur la seule image LCP.
3. `width` et `height` sur chaque image : décalage cumulé de mise en page (CLS) visé < 0,1.
4. Zéro bibliothèque d'interface. Les trois îles JavaScript autorisées : filtre du catalogue, validation de formulaire, bouton WhatsApp flottant. Toute autre île passe par le lead.
5. Polices auto-hébergées, aucun appel à un domaine tiers hors mesure d'audience.
6. `public/_headers` : `Cache-Control: public, max-age=31536000, immutable` sur `/_astro/*` et les images ; `max-age=3600` sur le HTML.
7. Pas de carte Google Maps : image statique cliquable vers l'application de cartes du téléphone (économie mesurée : environ 500 Ko et 25 requêtes).

---

## 8. Données structurées (JSON-LD)

### 8.1 `Organization` — injecté une seule fois, sur toutes les pages, depuis `site.yml`

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://graceclean.com/#organization",
  "name": "Grace Clean",
  "slogan": "La propreté, notre priorité",
  "url": "https://graceclean.com/",
  "logo": {
    "@type": "ImageObject",
    "url": "https://graceclean.com/og/logo-512.png",
    "width": 512,
    "height": 512
  },
  "description": "Fabricant et distributeur de produits d'entretien ménager et d'hygiène à Douala, Cameroun.",
  "foundingDate": "2026-05",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "{site.yml → address.street}",
    "addressLocality": "Douala",
    "addressCountry": "CM"
  },
  "areaServed": [
    { "@type": "City", "name": "Douala" },
    { "@type": "City", "name": "Yaoundé" }
  ],
  "contactPoint": [{
    "@type": "ContactPoint",
    "telephone": "{site.yml → phone_main}",
    "contactType": "sales",
    "availableLanguage": ["fr"],
    "areaServed": "CM"
  }],
  "sameAs": ["{site.yml → social[]}"]
}
```

### 8.2 `Product` — un bloc par fiche produit, une `Offer` par variante

Pas de prix en phase 1 : chaque `Offer` porte `availability` et `priceSpecification` absents, ce qui reste valide pour Google tant qu'aucun `price` n'est annoncé. Le champ `price` est ajouté en phase 2 sans changer la structure.

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "@id": "https://graceclean.com/produits/eau-de-javel/#product",
  "name": "Eau de Javel — Action désinfectante",
  "description": "{short_description}",
  "sku": "GC-JAV-1L",
  "category": "Désinfectants",
  "image": [
    "https://graceclean.com/_astro/eau-de-javel-1l-1280.webp",
    "https://graceclean.com/_astro/eau-de-javel-carton-1280.webp"
  ],
  "brand": { "@type": "Brand", "name": "Grace Clean" },
  "manufacturer": { "@id": "https://graceclean.com/#organization" },
  "url": "https://graceclean.com/produits/eau-de-javel/",
  "hasVariant": [
    {
      "@type": "Product",
      "sku": "GC-JAV-1L",
      "name": "Eau de Javel — Action désinfectante — 1 L",
      "size": "1 L",
      "offers": {
        "@type": "Offer",
        "availability": "https://schema.org/InStock",
        "businessFunction": "http://purl.org/goodrelations/v1#Sell",
        "seller": { "@id": "https://graceclean.com/#organization" },
        "areaServed": "CM",
        "url": "https://graceclean.com/produits/eau-de-javel/#ref-GC-JAV-1L"
      }
    },
    {
      "@type": "Product",
      "sku": "GC-JAV-5L",
      "name": "Eau de Javel — Action désinfectante — 5 L",
      "size": "5 L",
      "offers": {
        "@type": "Offer",
        "availability": "https://schema.org/InStock",
        "seller": { "@id": "https://graceclean.com/#organization" },
        "areaServed": "CM",
        "url": "https://graceclean.com/produits/eau-de-javel/#ref-GC-JAV-5L"
      }
    }
  ]
}
```

Règles : `availability` vaut `InStock` si `variants[].available` est vrai, `OutOfStock` sinon. Une variante `available: false` reste dans `hasVariant`. Aucun `aggregateRating` ni `review` tant qu'il n'y a pas d'avis réels. Le bloc est validé au build par un test de schéma (lot QA) ; un produit dont le JSON-LD est invalide fait échouer le build.

### 8.3 Autres balisages retenus

`BreadcrumbList` sur les fiches produit et le catalogue. `WebSite` avec `potentialAction` de recherche **seulement si** la recherche par mot-clé (« Souhaitable » au § 6 du CDC) est retenue. Pas de `LocalBusiness` : il ferait doublon avec `Organization` et la fiche Google Business Profile, qui reste la source pour le référencement local.

---

## 9. Critères d'acceptation du lot L1

- [x] Les dix blocs du § 5.1 sont tous représentés dans le schéma de contenu, et dans l'ordre (§ 1.1).
- [x] Plusieurs contenances par produit, chacune avec sa référence et son conditionnement carton ; le filtre par contenance est dérivé des variantes (§ 1.2, § 2.4).
- [x] Aucun champ de prix exposé publiquement ; `price_xaf` existe, est nullable, non exposé en Decap, non lu par un composant (§ 1.4, § 6.2).
- [x] Deux contrats de formulaire distincts et complets : champs, validation, messages d'erreur en français, charge utile, réponses, codes d'erreur, anti-spam, accusé de réception (§ 3.3 à § 3.6).
- [x] Chaque page a un budget chiffré en Ko et en requêtes ; l'accueil tient à 1 150 Ko et 28 requêtes, sous les seuils de 1,5 Mo et 50 requêtes du § 10 (§ 7).
- [x] L'internationalisation est prévue dans l'arborescence et la configuration, sans être implémentée (§ 5.2).
- [x] Aucune dépendance payante : Astro, Decap CMS, Cloudflare Pages/Functions/D1/KV/Access/Cron en offre gratuite, MailChannels, police libre, Plausible auto-hébergé ou Umami.
- [x] Hypothèses listées explicitement (§ 10).

---

## 10. Hypothèses prises — À VALIDER

| # | Hypothèse | Conséquence si fausse |
| --- | --- | --- |
| H1 | Le domaine retenu est `graceclean.com`. Toutes les URL absolues et les adresses e-mail en découlent. | Remplacement global, 15 min, aucun impact de structure. |
| H2 | Les contenances au lancement sont 1 L, 5 L et 20 L ; seul le 1 L est déjà en production (§ 5.2 du CDC n'en liste qu'une). | Aucun : le modèle accepte 1 à 6 variantes par produit. |
| H3 | Les valeurs de conditionnement par carton (12 × 1 L, 4 × 5 L, poids, dimensions) sont des exemples. Le client doit les fournir — c'est une case ouverte de l'annexe du CDC. | Les fiches partent avec un conditionnement faux ; bloquant pour les grossistes, pas pour le code. |
| H4 | Deux catégories au lancement : désinfectants et savons liquides. Le CDC prévoit « autres catégories à venir ». | Aucun : ajout par le client sans développeur. |
| H5 | Le client dispose d'un compte GitHub (ou accepte d'en créer un) pour se connecter à Decap. | Repli : Netlify Identity sur un dépôt miroir, ou mot de passe unique via Cloudflare Access, +0,5 j. |
| H6 | La mesure d'audience sera **Umami auto-hébergé ou Plausible en offre gratuite/communautaire**, sans cookie, donc sans bandeau. Le § 4.8 du CDC évoque une « information cookies » : elle devient un paragraphe dans la politique de confidentialité. | Si un outil à cookies est imposé, un bandeau conforme devient nécessaire : +0,5 j au lot Frontend. |
| H7 | Le délai de réponse annoncé, « 48 h ouvrées » (§ 4.6 du CDC pour les grossistes), s'applique aussi aux contacts simples. | Changement d'une chaîne dans le gabarit d'e-mail. |
| H8 | Le consentement explicite (case à cocher) est exigé sur les deux formulaires, bien que le CDC ne l'impose pas. Posture retenue au vu du § 12 (usage limité des coordonnées). | Retirer la case est trivial ; la garder est plus sûr. |
| H9 | La rétention des demandes est fixée à 24 mois, valeur non précisée par le CDC. | Modification d'une constante et d'un paragraphe de la politique de confidentialité. |

---

## 11. Ce que je remonte au lead

1. **L'écran de lecture des demandes (§ 4.3) n'est pas gratuit.** Le § 9 du CDC exige que les demandes soient consultables dans l'administration, pas seulement par e-mail. Cela vaut un demi-lot Backend (environ 4 h) qui n'apparaît pas dans le découpage initial. À arbitrer : le financer, ou assumer l'e-mail seul et le dire au client.
2. **Conditionnements par carton manquants** (H3). Les fiches grossistes sont inexploitables sans eux, et c'est la cible commerciale numéro un. À réclamer avant le lot Frontend, pas avant la mise en ligne.
3. **L'URL par contenance est un alias, pas une page** (§ 5.3). Décision prise seule parce qu'elle est réversible et que l'exemple du CDC continue de fonctionner. Si le client tient à une page par contenance, cela se décide maintenant, pas après le lot Frontend.
