# Quiz grades de l'armée belge

Site statique (un seul fichier `index.html`, aucune compilation nécessaire).

## Déployer sur Vercel

**Option 1 – sans ligne de commande**
1. Mets ce dossier dans un dépôt GitHub (ou GitLab / Bitbucket).
2. Sur vercel.com : *Add New… → Project*, importe le dépôt.
3. Framework Preset : **Other**. Laisse Build Command et Output Directory vides.
4. Clique sur *Deploy*.

**Option 2 – avec la CLI**
```bash
npm i -g vercel
cd grades-armee-belge
vercel          # premier déploiement (preview)
vercel --prod   # mise en production
```

## Tester en local
Ouvre simplement `index.html` dans ton navigateur, ou :
```bash
npx serve .
```

## Contenu
- `index.html` : l'application (quiz + liste, insignes dessinés en SVG)
- `favicon.svg` : icône de l'onglet
- `vercel.json` : configuration Vercel (facultative)

La progression du quiz est enregistrée dans le navigateur (localStorage).
Insignes schématiques d'après l'article Wikipédia « Grades de l'armée belge » (AR du 28 février 2007).
