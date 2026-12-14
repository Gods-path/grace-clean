# Site vitrine Grace Clean

Site vitrine du fabricant de produits d'entretien Grace Clean (Douala, Cameroun). Astro en
génération statique, Decap CMS, Cloudflare Pages. Phase 1 : vitrine et catalogue, sans vente en
ligne ni prix public.

## Par où commencer

1. **Installer la machine** : `docs/INSTALLATION-VSCODE.md`, du début à la fin. Rien d'autre à faire
   avant d'avoir terminé ce guide.
2. **Lire les règles du dépôt** : `CLAUDE.md`. Claude Code les charge à chaque session ; les lire une
   fois évite de les redécouvrir dans un rejet de lot.
3. **Lire les contrats figés** : `docs/contrats/L1-contrats-techniques.md`. Ce sont les interfaces que
   tous les lots consomment sans les modifier.
4. **Lancer les deux premiers lots** : `docs/lots/L4.md` (maquettes, sur le chemin critique, en
   attente de validation du client) et `docs/lots/L2.md` (textes, qui bloquent L5 et L9). La
   procédure est dans « Lancer un lot » du guide d'installation.

## Où est quoi

| Chemin | Contenu |
| --- | --- |
| `CLAUDE.md` | règles permanentes : socle, interdictions, budget de performance, conventions, commandes |
| `.claude/agents/` | les sept sous-agents : architecte, backend, frontend, donnees, devops, qa, documentation |
| `docs/INSTALLATION-VSCODE.md` | installation de la machine et conduite des lots, pas à pas |
| `docs/lots/` | un brief autonome par lot, de `L1.md` à `L14.md` |
| `docs/contrats/` | les contrats techniques figés par le lot L1 |
| `docs/suivi.md` | l'état de chaque lot, les décisions du lead, les hypothèses à valider |
| `docs/qa/` | les rapports de recette de l'agent QA |

## Ordre d'exécution des lots

```
L1 (livré)
 ├─ L2 textes ──┐
 ├─ L3 images ──┤
 └─ L4 maquettes┤
                └─> L5 socle ─> L6 catalogue ─> L8 contact + revendeur
L1 ─> L7 formulaires ─> L7b écran des demandes
L1 ─> L9 Decap        L1 ─> L10 domaine et hébergement
L5 ─> L11 SEO et pages légales
tout ─> L14 intégration ─> L12 recette ─> L13 guide client et formation
```

Le détail des dépendances est dans chaque brief, rubrique « Dépend de ».

## Commandes

Voir la section « Commandes du projet » de `CLAUDE.md`.
