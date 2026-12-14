# Suivi des lots — site vitrine Grace Clean

États possibles : À cadrer · Prêt · En cours · À vérifier · Rejeté · Accepté · Bloqué.
Un lot bloqué remonte au lead, jamais à un autre agent.

| Lot | Intitulé | Agent | Dépend de | État | Branche | Note |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | Contrats techniques | architecte | — | Accepté | — | livré, `docs/contrats/` |
| L2 | Textes du site | documentation | L1 | Prêt | | |
| L3 | Images | donnees | L1, L2 (alt) | Prêt | | |
| L4 | Maquettes | frontend | L1 | Prêt | | validation client requise |
| L5 | Socle et pages éditoriales | frontend | L4, L2, L3 | À cadrer | | attend L4 validé |
| L6 | Catalogue et fiche produit | frontend | L5 | À cadrer | | |
| L7 | Fonctions des formulaires | backend | L1, L9 (migration) | Prêt | | |
| L7b | Écran de lecture des demandes | backend | L7 | À cadrer | | |
| L8 | Contact et Revendeur | frontend | L6, L7 | À cadrer | | |
| L9 | Decap, migration, références | donnees | L1, L2, L3, L5 | À cadrer | | |
| L10 | Domaine, hébergement, e-mails | devops | L1 | Prêt | | comptes externes requis |
| L11 | SEO technique et pages légales | documentation | L5, L6 | À cadrer | | |
| L12 | Recette des 18 points | qa | L14 | À cadrer | | jamais l'agent producteur |
| L13 | Guide client et formation | documentation | L9, L7b, L12 | À cadrer | | |
| L14 | Intégration | lead + architecte | L5…L11 | À cadrer | | |

## Décisions du lead, une ligne chacune

| Date | Décision | Réversible |
| --- | --- | --- |
| 2026-12-11 | L'écran de lecture des demandes est financé : c'est le lot L7b. | oui |
| 2026-12-11 | L'URL canonique reste au niveau du produit ; une redirection 301 par contenance. | oui |
| 2026-12-11 | Mesure d'audience sans cookie, donc pas de bandeau de consentement. | oui |

## Hypothèses à valider par le client

| # | Hypothèse | Conséquence si fausse |
| --- | --- | --- |
| H1 | Le domaine est `graceclean.com`. | remplacement global, 15 min |
| H2 | Contenances au lancement : 1 L, 5 L, 20 L. | aucune, le modèle accepte 1 à 6 variantes |
| H3 | Les conditionnements par carton sont des exemples, à fournir par le client. | fiches grossistes inexploitables |
| H4 | Deux catégories au lancement. | aucune, ajout sans développeur |
| H5 | Le client dispose d'un compte GitHub. | repli : accès par Cloudflare Access, +0,5 j |
| H6 | Mesure d'audience sans cookie. | si outil à cookies imposé, bandeau à ajouter, +0,5 j |
| H7 | « Sous 48 h ouvrées » s'applique aussi aux contacts simples. | une chaîne dans le gabarit d'e-mail |
| H8 | Case de consentement exigée sur les deux formulaires. | retirer la case est trivial |
| H9 | Rétention des demandes : 24 mois. | une constante et un paragraphe |
