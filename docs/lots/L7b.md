## LOT L7b — Écran de lecture des demandes
**Agent** : Backend
**Dépend de** : L7 (`functions/_lib/db.ts` livré), L1 (§ 4.3)
**Charge estimée** : 3 h optimiste / 4 h réaliste / 6 h pessimiste

### Objectif
Livrer la page protégée `/admin/demandes` qui liste les demandes reçues, permet de les filtrer, de
les rechercher par référence, de les marquer traitées et d'exporter la sélection en CSV.

### Contexte nécessaire
Le cahier des charges exige que chaque envoi soit « conservé dans l'administration du site, afin
qu'aucune demande ne soit perdue si un e-mail se perd ». L'e-mail reste le canal principal ; cet
écran est le filet. Le client le consulte depuis un téléphone Android, en 4G.

La protection d'accès est assurée par Cloudflare Access, configuré au lot L10. **Tu n'implémentes
aucune authentification maison**, aucun mot de passe, aucun jeton de session : la fonction se contente
de servir la page, l'accès est filtré en amont.

### Hors périmètre
- La configuration de Cloudflare Access, les comptes autorisés : lot L10.
- Les deux endpoints de formulaires : lot L7.
- Decap CMS et la gestion du contenu : lot L9.
- Toute modification d'une demande autre que son `status`. Pas de suppression manuelle depuis
  l'écran : la purge est une tâche planifiée.
- Tout ce qui vit dans `src/`.

### Entrées
- `docs/contrats/L1-contrats-techniques.md` § 4.2 (schéma et index), § 4.3 (contenu de l'écran), § 4.4 (purge).
- `functions/_lib/db.ts` livré par L7.
- Liaison `DB` (D1, base `graceclean`).

### Livrable attendu
1. `functions/admin/demandes.ts` : page HTML rendue côté serveur, listant les 100 dernières demandes
   par date décroissante, avec les colonnes référence, date, type, nom, ville, téléphone cliquable,
   statut.
2. Filtre par `type`, filtre par `status`, recherche par référence.
3. Un bouton « Marquer traitée » par ligne, appelant
   `functions/api/requests/[reference]/status.ts` — `POST /api/requests/<reference>/status`.
4. Export CSV de la sélection courante.
5. Les cas de test et leurs résultats dans `docs/qa/jeux-de-tests-L7b.md`.

### Critères d'acceptation
- [ ] `/admin/demandes` liste les 100 dernières demandes, les plus récentes en premier, avec les sept colonnes attendues.
- [ ] Une demande de type `contact` et une de type `quote` s'affichent toutes deux correctement, et le détail d'un devis montre les `items` (référence, quantité, unité).
- [ ] Le filtre `type` et le filtre `status` fonctionnent, se combinent, et leur état est dans l'URL.
- [ ] La recherche par référence trouve une demande sur sa référence exacte, et ne renvoie rien sur une référence inexistante sans erreur serveur.
- [ ] « Marquer traitée » passe `status` de `new` à `done` et la page reflète le changement au rechargement.
- [ ] `POST /api/requests/<reference>/status` n'accepte que les quatre valeurs `new`, `in_progress`, `done`, `spam`, et renvoie `422` sur toute autre valeur.
- [ ] Une référence inexistante renvoie `404`, pas `500`.
- [ ] L'export CSV respecte le filtre courant, est encodé en UTF-8 avec BOM pour s'ouvrir correctement dans un tableur, et ses colonnes portent des intitulés en français.
- [ ] Le téléphone est un lien `tel:` et se compose d'un seul appui sur mobile.
- [ ] La page est lisible et utilisable à 360 px de large : aucune colonne tronquée, aucun défilement horizontal, zones cliquables ≥ 44 px.
- [ ] La page pèse ≤ 120 Ko et tient en ≤ 8 requêtes, sans police distante, sans image décorative, sans bibliothèque.
- [ ] Aucune authentification implémentée dans le code : aucun mot de passe, aucun jeton, aucune session. Vérifié par relecture.
- [ ] Les requêtes utilisent les index existants : la liste passe par `idx_requests_created`, les filtres par `idx_requests_type_status`. Le plan d'exécution est consigné.
- [ ] Aucune donnée personnelle dans les logs de la fonction.
- [ ] Aucune dépendance npm ajoutée.

### Contraintes techniques
TypeScript, Pages Function, HTML rendu côté serveur, aucun framework côté client, aucun JavaScript
au-delà de ce qu'exigent les boutons de statut et l'export. Requêtes D1 paramétrées, jamais de SQL
concaténé. Tu ne touches ni `src/`, ni `migrations/`, ni `wrangler.toml`.

### Format de retour
Les fichiers créés avec leur chemin, les critères cochés un par un avec la commande lancée et la
réponse obtenue, le poids et le nombre de requêtes de la page, les hypothèses prises et la dette
introduite, trois lignes de résumé au maximum.
