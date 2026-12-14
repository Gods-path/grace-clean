# Installer la machine et conduire le projet Grace Clean dans VS Code

Guide pas à pas. Il ne suppose rien d'acquis. Suis les parties dans l'ordre : chacune se termine par
une vérification, et tu ne passes à la suivante que si la vérification passe.

Les commandes sont à taper dans un **terminal**. Sur Windows, ouvre « PowerShell » depuis le menu
Démarrer. Sur macOS, ouvre « Terminal » depuis le dossier Applications > Utilitaires. Tape la
commande, puis appuie sur Entrée.

Durée totale, première installation comprise : une à deux heures.

---

## Sommaire

1. [Installer VS Code](#1-installer-vs-code)
2. [Installer Node.js](#2-installer-nodejs)
3. [Installer Git](#3-installer-git)
4. [Installer Claude Code et connecter ton compte](#4-installer-claude-code-et-connecter-ton-compte)
5. [Installer l'extension Claude Code pour VS Code](#5-installer-lextension-claude-code-pour-vs-code)
6. [Créer le dépôt et poser la structure du projet](#6-créer-le-dépôt-et-poser-la-structure-du-projet)
7. [Comprendre les fichiers d'agents et savoir en appeler un](#7-comprendre-les-fichiers-dagents-et-savoir-en-appeler-un)
8. [Lancer un lot](#8-lancer-un-lot)
9. [Enchaîner les lots en respectant les dépendances](#9-enchaîner-les-lots-en-respectant-les-dépendances)
10. [Les comptes externes à créer](#10-les-comptes-externes-à-créer)
11. [Tester réellement sur un Android d'entrée de gamme](#11-tester-réellement-sur-un-android-dentrée-de-gamme)
12. [Quand ça ne marche pas](#12-quand-ça-ne-marche-pas)

---

## 1. Installer VS Code

VS Code est l'éditeur dans lequel tout le projet va se passer.

1. Ouvre https://code.visualstudio.com/ dans ton navigateur.
2. Clique sur le gros bouton de téléchargement : le site détecte ton système.
3. Ouvre le fichier téléchargé et laisse l'installation se faire. Sur Windows, coche « Ajouter à
   PATH » si la case est proposée. Sur macOS, glisse l'application dans le dossier Applications.
4. Lance VS Code.

**Vérification** : VS Code s'ouvre et affiche son écran d'accueil.

Il faut la version 1.94.0 ou plus récente pour l'extension Claude Code. Une installation neuve est
largement au-delà. Pour le vérifier plus tard : menu **Code > À propos de Visual Studio Code** sur
macOS, **Aide > À propos** sur Windows.

---

## 2. Installer Node.js

Node.js fait tourner le site en local pendant le développement.

1. Ouvre https://nodejs.org/ et télécharge la version **LTS** (celle recommandée, pas la « Current »).
2. Installe-la en laissant toutes les options par défaut.
3. **Ferme complètement VS Code et le terminal**, puis rouvre un terminal : c'est nécessaire pour que
   les nouvelles commandes soient reconnues.
4. Tape :

```bash
node --version
npm --version
```

**Vérification** : la première commande affiche un numéro commençant par `v20`, `v22` ou plus haut.
La seconde affiche un numéro aussi. Si l'une répond « commande introuvable » ou « n'est pas reconnu »,
l'installation n'est pas terminée : relance l'installateur et redémarre l'ordinateur.

---

## 3. Installer Git

Git enregistre l'historique du code. Decap CMS s'appuie dessus : quand le client publie un produit,
c'est un enregistrement Git qui part.

### Sur Windows

1. Ouvre https://git-scm.com/downloads/win et télécharge l'installateur.
2. Installe-le en laissant les options par défaut. Il apporte aussi « Git Bash », dont Claude Code se
   sert pour lancer des commandes.

### Sur macOS

Tape dans le terminal :

```bash
git --version
```

Si macOS propose d'installer les outils de développement, accepte. Sinon, Git est déjà là.

### Dans les deux cas, dis à Git qui tu es

```bash
git config --global user.name "Chris"
git config --global user.email "ton-adresse@exemple.com"
```

Utilise l'adresse e-mail de ton compte GitHub (partie 10).

**Vérification** : `git --version` affiche un numéro de version.

---

## 4. Installer Claude Code et connecter ton compte

Claude Code est l'agent qui va écrire le code. Il existe en deux formes qui partagent la même
connexion : une commande `claude` dans le terminal, et une extension dans VS Code. Installe les deux :
l'extension pour le travail quotidien, la commande pour les cas où tu as besoin du terminal.

Il te faut un abonnement Claude payant (Pro, Max, Ultra, Team ou Enterprise). Le plan gratuit ne donne
pas accès à Claude Code.

### Installer la commande

**macOS, Linux, ou WSL** :

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows, dans PowerShell** :

```powershell
irm https://claude.ai/install.ps1 | iex
```

La commande n'affiche rien pendant le téléchargement. C'est normal. Quand elle rend la main, **ouvre
un nouveau terminal** et tape :

```bash
claude --version
```

**Vérification** : un numéro de version s'affiche, par exemple `2.1.211 (Claude Code)`. Si le terminal
répond que `claude` est introuvable, c'est que le dossier d'installation n'est pas encore dans le
chemin du système : ferme tous les terminaux, rouvre-en un, et réessaie. Si cela persiste, redémarre
l'ordinateur.

### Connecter ton compte

Dans un terminal, tape :

```bash
claude
```

Une session interactive s'ouvre et te propose de te connecter. Choisis l'abonnement claude.ai, suis la
page qui s'ouvre dans ton navigateur, puis reviens au terminal. Pour sortir de la session, tape
`/exit`.

**Vérification** : relance `claude`, pose-lui une question quelconque, obtiens une réponse.

---

## 5. Installer l'extension Claude Code pour VS Code

1. Ouvre VS Code.
2. Ouvre le panneau des extensions : icône des quatre carrés dans la barre de gauche, ou
   `Ctrl+Maj+X` (`Cmd+Maj+X` sur macOS).
3. Cherche **Claude Code**. L'extension est publiée par **Anthropic** ; son identifiant est
   `anthropic.claude-code`. Clique sur **Install**.
4. Ouvre un fichier quelconque, puis clique sur l'icône Claude — une étoile orange — en haut à droite
   de l'éditeur. Le panneau de discussion s'ouvre sur le côté.
5. Si le panneau demande de se connecter, clique sur **Claude.ai subscription** et termine dans le
   navigateur. Si tu t'es déjà connecté à la partie 4, la connexion est partagée et rien ne t'est
   demandé.

**Vérification** : le panneau Claude est ouvert à droite, tu écris « bonjour » dans la zone de saisie
en bas, tu appuies sur Entrée, et tu obtiens une réponse.

Pour une visite guidée dans VS Code : `Ctrl+Maj+P` (`Cmd+Maj+P` sur macOS), puis tape
**Claude Code: Open Walkthrough**.

---

## 6. Créer le dépôt et poser la structure du projet

### 6.1 Créer le dossier et copier le kit

Choisis un emplacement, par exemple `~/projets` sur macOS ou `C:\projets` sur Windows.

```bash
mkdir -p ~/projets/graceclean-site
cd ~/projets/graceclean-site
```

Sur Windows, dans PowerShell :

```powershell
mkdir C:\projets\graceclean-site
cd C:\projets\graceclean-site
```

Copie dans ce dossier le contenu du kit que tu as reçu : `CLAUDE.md`, `README.md`, le dossier
`.claude/` et le dossier `docs/`.

> Sur macOS, le dossier `.claude` commence par un point : il est caché dans le Finder. Appuie sur
> `Cmd+Maj+.` pour afficher les fichiers cachés. Sur Windows, dans l'Explorateur, onglet
> **Affichage**, coche **Éléments masqués**.

### 6.2 Vérifier la structure

```bash
ls -a
ls .claude/agents
ls docs/lots
```

Tu dois voir :

```
.claude/  CLAUDE.md  README.md  docs/

architecte.md  backend.md  devops.md  documentation.md  donnees.md  frontend.md  qa.md

L1.md  L10.md  L11.md  L12.md  L13.md  L14.md  L2.md  L3.md  L4.md
L5.md  L6.md  L7.md  L7b.md  L8.md  L9.md
```

### 6.3 Démarrer l'historique Git

```bash
git init
git add .
git commit -m "Initial: kit agents, contrats L1, briefs de lots"
```

### 6.4 Ouvrir le projet dans VS Code

```bash
code .
```

Si `code` n'est pas reconnu sur macOS : dans VS Code, `Cmd+Maj+P`, puis
**Shell Command: Install 'code' command in PATH**. Sinon, ouvre simplement VS Code et fais
**Fichier > Ouvrir le dossier**, puis choisis `graceclean-site`.

**Vérification** : VS Code affiche l'arborescence du projet dans la barre de gauche, et le panneau
Claude est disponible à droite.

### 6.5 Vérifier que Claude lit bien les règles

Dans le panneau Claude, écris :

```
Résume-moi en cinq lignes les interdictions listées dans CLAUDE.md.
```

**Vérification** : la réponse parle de dépendances payantes, de police payante, de prix public, de
bibliothèque d'interface et des trois îles JavaScript. Si elle parle d'autre chose, c'est que Claude
ne lit pas `CLAUDE.md` : vérifie que le fichier est bien à la racine du dossier ouvert, puis relance
VS Code.

---

## 7. Comprendre les fichiers d'agents et savoir en appeler un

### Ce qu'est un sous-agent

Un sous-agent est un Claude spécialisé, avec son propre périmètre, ses propres outils et ses propres
règles. Il travaille dans sa propre conversation : il ne voit pas l'historique de la tienne, il ne
connaît pas les autres lots. C'est voulu — c'est ce qui l'empêche de dériver.

Concrètement, c'est un fichier Markdown. Les sept du projet sont dans `.claude/agents/` :

| Fichier | Nom à invoquer | Ce qu'il fait |
| --- | --- | --- |
| `architecte.md` | `architecte` | contrats, schémas, arborescence, budgets |
| `backend.md` | `backend` | tout `functions/` : formulaires, base, e-mails |
| `frontend.md` | `frontend` | tout `src/` : maquettes, pages, composants |
| `donnees.md` | `donnees` | migrations, images, Decap, saisie des produits |
| `devops.md` | `devops` | build, déploiement, domaine, e-mails, sauvegardes |
| `qa.md` | `qa` | recette et rapport d'anomalies |
| `documentation.md` | `documentation` | tous les textes, le guide client, la formation |

### Où ils se posent

- `.claude/agents/` **à la racine du projet** : les agents du projet. Ils sont versionnés avec le
  code, et c'est là que vivent les sept du kit.
- `~/.claude/agents/` : des agents personnels, disponibles dans tous tes projets. On ne s'en sert pas ici.

### Ce que contient un fichier d'agent

Un en-tête entre deux lignes `---`, puis les instructions :

```markdown
---
name: frontend
description: Construit les écrans du site Grace Clean avec Astro…
tools: Read, Grep, Glob, Write, Edit, Bash
model: opus
color: blue
---

# Agent Frontend — site vitrine Grace Clean
…
```

Seuls `name` et `description` sont obligatoires. `tools` limite les outils auxquels l'agent a accès ;
sans cette ligne, il hérite de tous. `model` choisit le modèle. La `description` est ce qui décide
quand Claude délègue tout seul à cet agent : elle est écrite pour cela, ne la raccourcis pas.

### Comment en appeler un

Trois façons, dans le panneau Claude de VS Code :

1. **En le nommant** : « Utilise l'agent frontend pour exécuter le lot L5. »
2. **Par mention** : tape `@`, choisis l'agent dans la liste qui apparaît, ou écris
   `@agent-frontend` directement.
3. **Sans rien dire** : si ta demande correspond à la `description` d'un agent, Claude lui délègue de
   lui-même. Pour ce projet, ne compte pas sur ce cas : nomme toujours l'agent, c'est la règle de
   pilotage « un agent, un lot, à la fois ».

**Vérification** : dans le panneau Claude, écris `@` et vérifie que les sept agents apparaissent dans
la liste. S'ils n'apparaissent pas, relance VS Code : les fichiers d'agents sont lus au démarrage.

### Les trois règles de pilotage à ne jamais contourner

1. **L'architecte passe en premier et seul.** Les contrats qu'il produit sont figés avant tout travail
   parallèle. Pour ce projet c'est déjà fait : le lot L1 est livré.
2. **Deux agents ne modifient jamais le même dossier.** Le tableau des frontières est dans
   `CLAUDE.md`. Si deux lots doivent toucher au même endroit, ils se font l'un après l'autre.
3. **L'agent QA n'est jamais celui qui a produit le lot testé.** Tu ne demandes jamais à `frontend` de
   recetter son propre travail.

---

## 8. Lancer un lot

Un lot se lance toujours de la même façon. Exemple avec le lot L5.

### 8.1 Créer une branche

Dans le terminal intégré de VS Code (`Ctrl+ù`, ou menu **Terminal > Nouveau terminal**) :

```bash
git checkout -b lot/L5-socle-pages-editoriales
```

Une branche par lot. Si le lot est rejeté, tu jettes la branche sans rien casser.

### 8.2 Ouvrir le brief et vérifier ses dépendances

Ouvre `docs/lots/L5.md` dans VS Code. Lis la ligne **Dépend de**. Si un lot dont il dépend n'est pas
livré, tu ne lances pas celui-ci : va voir la partie 9.

### 8.3 Donner le brief à l'agent

Dans le panneau Claude, écris exactement ceci :

```
Utilise l'agent frontend pour exécuter le lot L5.

Le brief est dans docs/lots/L5.md : lis-le intégralement et traite-le tel quel.
Les contrats figés sont dans docs/contrats/L1-contrats-techniques.md, sections citées
par le brief. Les règles du dépôt sont dans CLAUDE.md.

Tu ne sors pas du périmètre du brief. Tu ne touches pas aux dossiers qui ne t'appartiennent
pas. Si une information te manque, tu t'arrêtes et tu me le dis : tu n'inventes pas.

À la fin, rends le format de retour exigé par le brief, y compris la liste des critères
d'acceptation cochés un par un avec la preuve de chacun.
```

Ce message est volontairement le même pour tous les lots : seuls le nom de l'agent et le numéro de lot
changent. Copie-le, garde-le sous la main.

### 8.4 Pendant l'exécution

L'agent travaille dans sa propre conversation ; tu vois son avancement dans le panneau. Deux choses à
surveiller :

- **Les modifications de fichiers.** Par défaut, les conversations démarrent en mode automatique :
  l'agent modifie les fichiers sans demander. Si tu préfères approuver chaque modification, bascule en
  mode manuel depuis le sélecteur de mode, en bas du panneau.
- **Le périmètre.** Si tu le vois ouvrir un fichier qui n'est pas à lui — un agent `frontend` qui
  entre dans `functions/`, par exemple — arrête-le et rejette le lot. On ne corrige pas à la place
  d'un agent : on réécrit le brief et on relance.

### 8.5 Vérifier le livrable

C'est ta partie, et elle ne se délègue pas. Quatre contrôles, dans cet ordre. **Le premier qui échoue
arrête la revue et renvoie le lot en rejet.**

1. **Périmètre** — rien de plus que ce qui était demandé, rien de moins. Un bonus non demandé est un
   défaut : il n'est ni spécifié ni testé.
2. **Critères d'acceptation** — tu reprends la liste du brief et tu vérifies chaque case toi-même.
   Cochée par l'agent ne veut pas dire vérifiée.
3. **Contrats** — les noms de champs, les URL, les codes d'erreur, les messages français sont
   identiques à ceux du document L1. Un écart casse un autre lot.
4. **Dette introduite** — dépendances ajoutées, contournements, points à reprendre. Consignés, jamais
   passés sous silence.

Pour le contrôle 4, une commande utile :

```bash
git diff --stat main
cat package.json
```

### 8.6 Accepter ou rejeter

**Si tout passe** :

```bash
npm run build
git add .
git commit -m "L5: socle Astro et pages editoriales"
git checkout main
git merge lot/L5-socle-pages-editoriales
```

Puis note le lot comme accepté dans ton suivi.

**Si un critère échoue** : tu jettes la branche et tu relances avec un brief complété.

```bash
git checkout main
git branch -D lot/L5-socle-pages-editoriales
```

Avant de relancer, modifie `docs/lots/L5.md` : si l'agent a dérivé, c'est que le brief lui laissait la
place. Ajoute la précision manquante dans **Hors périmètre** ou dans **Contraintes techniques**, puis
recommence à l'étape 8.1.

> Un lot rejeté deux fois de suite n'est pas un problème d'exécution mais de découpage : redécoupe-le
> en deux lots plus petits avant de le relancer une troisième fois.

---

## 9. Enchaîner les lots en respectant les dépendances

### L'ordre d'exécution

```
L1 Architecte — contrats                                   [LIVRÉ]
│
├── peuvent partir en parallèle, tout de suite :
│   ├── L2  Documentation — textes du site
│   ├── L3  Données — images                      (a besoin des alt de L2 en fin de course)
│   ├── L4  Frontend — maquettes                  (validation client requise à la fin)
│   ├── L7  Backend — fonctions des formulaires
│   ├── L9  Données — Decap, migration, références (a besoin de L2 et L3 pour la saisie)
│   └── L10 DevOps — domaine, hébergement, e-mails, sauvegardes
│
├── L5  Frontend — socle et pages éditoriales      ← attend L4 validé, L2, L3
│   ├── L6  Frontend — catalogue et fiche produit  ← attend L5
│   │   └── L8  Frontend — Contact et Revendeur    ← attend L6 et L7
│   └── L11 Documentation — SEO et pages légales   ← attend L5 et L6
│
├── L7b Backend — écran de lecture des demandes    ← attend L7
│
└── L14 Intégration                                ← attend L5, L6, L7, L7b, L8, L9, L10, L11
    └── L12 QA — recette des 18 points             ← attend L14
        └── L13 Documentation — guide et formation  ← attend L12
```

### Le chemin critique

**L4 → L5 → L6 → L8 → L14 → L12 → L13.** C'est la chaîne la plus longue : tout retard dessus décale
la mise en ligne. Deux points d'attention :

- **L4 attend une validation du client**, pas seulement une livraison d'agent. Lance L4 en premier,
  même si d'autres lots semblent plus urgents : tant que la maquette n'est pas validée, L5 ne peut pas
  démarrer, et L6 et L8 non plus.
- **L7 n'est pas sur le chemin critique** mais L8 en dépend. Lance L7 tôt, en parallèle, pour qu'il
  n'attende personne.

### La règle à ne pas enfreindre

Deux agents ne travaillent jamais en même temps sur le même dossier. En pratique, cela veut dire :

- Un seul lot Frontend à la fois. L5, L6 et L8 se font l'un après l'autre, jamais ensemble.
- L7 et L7b, tous deux Backend, se font l'un après l'autre.
- En revanche un lot Frontend et un lot Backend peuvent tourner en même temps : leurs dossiers ne se
  croisent pas.

Si tu lances deux conversations en parallèle dans VS Code, vérifie d'abord dans `CLAUDE.md`, tableau
des frontières, que leurs dossiers sont disjoints.

### Tenir un suivi

Crée un fichier `docs/suivi.md` et tiens-le à jour après chaque lot. Les sept états possibles :

| État | Signification |
| --- | --- |
| À cadrer | le brief est incomplet |
| Prêt | brief autonome, dépendances levées |
| En cours | agent au travail |
| À vérifier | livrable reçu, revue à faire |
| Rejeté | un critère non satisfait, brief à réécrire |
| Accepté | tous critères cochés et vérifiés |
| Bloqué | dépendance ou décision manquante |

Un lot bloqué remonte à toi, jamais à un autre agent.

---

## 10. Les comptes externes à créer

À faire une fois, avant les lots L9 et L10. Tous sont gratuits dans les usages du projet.

| Compte | Pourquoi | Où | Quand |
| --- | --- | --- | --- |
| **GitHub** | héberger le code, et servir de connexion au back-office Decap pour le client | https://github.com/signup | avant le lot L9 |
| **Cloudflare** | héberger le site, les fonctions, la base D1, l'espace KV, l'accès protégé | https://dash.cloudflare.com/sign-up | avant le lot L10 |
| **Registraire du domaine** | acheter `graceclean.com` | Cloudflare Registrar, ou un registraire local | avant le lot L10 |
| **Plausible ou Umami** | mesure d'audience sans cookie | https://plausible.io ou https://umami.is | pendant le lot L10 |

### Trois points qui ne se négocient pas

1. **Le domaine est enregistré au nom de Grace Clean**, avec l'adresse e-mail du client comme contact
   propriétaire, et **le client détient les identifiants du registraire**. Un domaine déposé à ton nom
   est un motif de refus du projet par le client. Si tu avances l'achat, les coordonnées du
   propriétaire sont celles du client dès le premier jour.
2. **Le client doit avoir son propre compte GitHub nominatif**, avec accès en écriture au dépôt. C'est
   ce compte qui lui ouvre Decap. Un compte partagé ne convient pas : le cahier des charges demande
   des comptes administrateurs nominatifs.
3. **Plausible est payant au-delà de son essai.** Si le budget ne le couvre pas, prends **Umami** en
   version gratuite, auto-hébergée ou en offre gratuite. Toute dépendance payante doit être annoncée
   et chiffrée : c'est une interdiction du dépôt.

### Pendant le projet, tu peux travailler sans ces comptes

Les lots L2, L3, L4, L5, L6, L7, L7b et L8 tournent entièrement en local. Seuls L9, L10, L14 et L12
ont besoin des comptes. Ne bloque pas le démarrage pour une inscription.

---

## 11. Tester réellement sur un Android d'entrée de gamme

Le cahier des charges l'exige : « testé réellement sur un Android d'entrée de gamme, pas seulement
dans un simulateur ». Plus de 80 % des visiteurs sont dans ce cas. Un test en simulateur ne détecte ni
la lenteur réelle, ni le coût des données, ni les surprises de Samsung Internet.

### 11.1 Voir le site local depuis le téléphone

L'ordinateur et le téléphone doivent être sur le même réseau Wi-Fi.

Lance le site en l'exposant au réseau :

```bash
npm run dev -- --host
```

La commande affiche deux adresses. Prends celle qui ressemble à `http://192.168.x.x:4321/` et tape-la
dans le navigateur du téléphone.

Pour tester aussi les formulaires et la base, il faut les Pages Functions :

```bash
npm run build
npx wrangler pages dev dist --ip 0.0.0.0
```

> Si le téléphone n'atteint pas l'adresse, c'est presque toujours le pare-feu de l'ordinateur.
> Autorise Node.js à communiquer sur le réseau privé, ou passe par un déploiement de préproduction
> Cloudflare Pages, ce qui est de toute façon nécessaire pour le lot L12.

### 11.2 Tester en 4G, pas en Wi-Fi

C'est le point que tout le monde saute, et c'est celui qui compte. Déploie d'abord sur la
préproduction Cloudflare Pages, puis sur le téléphone :

1. **Coupe le Wi-Fi.** Tu dois être en données mobiles.
2. **Vide le cache du navigateur** avant chaque mesure : paramètres du navigateur, effacer les données
   de navigation. Une mesure sur un cache chaud ne veut rien dire.
3. Ouvre la page et **chronomètre à la main** : combien de secondes avant que le contenu principal
   soit lisible ? L'objectif est moins de 2,5 secondes.
4. Note la consommation de données : paramètres Android, Réseau et Internet, Consommation des données,
   par application. L'accueil doit rester sous 1,5 Mo, et notre cible interne est 1 150 Ko.

### 11.3 La liste à dérouler sur le téléphone

- [ ] Accueil lisible sans zoom, sans défilement horizontal.
- [ ] Le bouton WhatsApp ouvre WhatsApp, avec la bonne conversation et le bon message déjà écrit.
- [ ] Un numéro de téléphone lance l'appel d'un seul appui.
- [ ] Le catalogue défile sans saccade avec tous les produits.
- [ ] Les deux filtres sont utilisables au doigt : aucune cible plus petite qu'un ongle de pouce.
- [ ] La fiche produit montre les contenances, les références et le conditionnement carton sans zoom.
- [ ] Le formulaire se remplit sans que le clavier cache le champ en cours de saisie.
- [ ] Le clavier numérique s'ouvre pour le téléphone, le clavier e-mail pour l'adresse.
- [ ] L'envoi du formulaire affiche la référence de la demande.
- [ ] L'image de carte ouvre l'application de cartes.
- [ ] Le même tour dans **Samsung Internet**, pas seulement dans Chrome.

### 11.4 Mesurer le score PageSpeed

Depuis l'ordinateur, ouvre https://pagespeed.web.dev/, entre l'adresse de la préproduction, et lis
l'onglet **Mobile**. L'objectif est 80 au minimum. Garde la capture : c'est une pièce de la recette.

### 11.5 Si tu n'as pas d'Android d'entrée de gamme

Emprunte-en un. Un appareil de milieu de gamme récent ne montre pas les mêmes problèmes. Si c'est
vraiment impossible, le point de recette est **non vérifié**, pas conforme, et tu le dis au client :
c'est l'un des 18 points qu'il déroulera avec toi.

---

## 12. Quand ça ne marche pas

| Symptôme | Cause la plus fréquente | Ce qu'il faut faire |
| --- | --- | --- |
| `claude` introuvable dans le terminal | le dossier d'installation n'est pas dans le chemin du système | ferme tous les terminaux, rouvre-en un ; sinon redémarre l'ordinateur |
| Les agents n'apparaissent pas après `@` | les fichiers d'agents sont lus au démarrage | relance VS Code ; vérifie que `.claude/agents/` est bien à la racine du dossier ouvert |
| Un agent ignore les règles du dépôt | `CLAUDE.md` n'est pas à la racine du dossier ouvert dans VS Code | vérifie l'emplacement du fichier, puis relance VS Code |
| Un agent sort de son périmètre | le brief laissait la place | rejette le lot, complète la rubrique **Hors périmètre** du brief, relance ; ne corrige pas à sa place |
| `npm run build` échoue sur un produit | une règle de validation du schéma est violée | lis le message : il nomme le champ et la règle ; c'est voulu, le build doit échouer |
| Le panneau Claude reste vide | l'extension n'a pas fini de démarrer, ou la connexion a expiré | relance VS Code, puis tape `/` dans la zone de saisie et choisis **Status** |
| Le téléphone n'atteint pas le site local | pare-feu de l'ordinateur | autorise Node.js sur le réseau privé, ou passe par la préproduction Cloudflare |
| Deux lots se marchent dessus dans Git | deux agents sur le même dossier | relis le tableau des frontières dans `CLAUDE.md` ; séquence les deux lots au lieu de les paralléliser |

Pour un diagnostic complet de l'installation :

```bash
claude doctor
```

---

## Récapitulatif : ta première journée

1. Parties 1 à 5 : installer la machine. Une heure.
2. Partie 6 : poser le projet, vérifier que Claude lit `CLAUDE.md`. Quinze minutes.
3. Partie 7 : vérifier que les sept agents apparaissent après `@`. Cinq minutes.
4. Lancer **L4** avec l'agent `frontend` : les maquettes sont sur le chemin critique et attendent une
   validation du client.
5. En parallèle, lancer **L2** avec l'agent `documentation` : les textes bloquent L5 et L9.
6. Pendant que ces deux lots tournent, créer les comptes GitHub et Cloudflare (partie 10).

Tu n'as rien d'autre à décider ce jour-là.
