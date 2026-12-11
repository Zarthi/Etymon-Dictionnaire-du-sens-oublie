## 8. Structure du projet

```
etymon/
  AGENTS.md
  README.md
  .claude/agents/        # agents de la rédaction : etymon-redacteur, etymon-relecteur, etymon-verificateur (modèle, réflexion)
  .claude/skills/        # etymon-lot : la compétence qui orchestre un lot
  docs/                  # méthode et son journal ; evolutions/ ; générés par npm run contrat : contrat, schémas JSON, consignes/
  atelier/               # dossiers et fiches en cours de rédaction, hors du dépôt
  LICENSE                # MIT (code)
  package.json
  vite.config.ts
  data/                  # CC BY-SA 4.0 (voir data/LICENSE.md)
    fiches/              # une fiche YAML par mot, rangée par initiale puis préfixe
      e/
        en/ennui.yaml
        et/etonner.yaml
      c/
        ch/chiffre.yaml
    candidats/           # mots à traiter, une liste par initiale
      e.yaml
    langues.json         # liste fermée des langues sources
    auteurs/             # une fiche par auteur (cicéron, lactance, eugen-bleuler…)
    ouvrages/            # une fiche par ouvrage (littre, gaffiot, bailly, tlfi, œuvres citées)
    themes.json          # liste des thèmes
    traditions.json      # liste fermée des traditions (juive, chrétienne…)
    comptes.json
    LICENSE.md
  scripts/
    lib/validation.ts    # règles de validation (fonctions pures)
    valider-fiches.ts    # npm run valider : lecture de data/ et rapport d'erreurs
    assembler-fiches.ts  # toutes les fiches, auteurs et ouvrages -> src/generes/ (au build)
    etat.ts              # npm run etat : avancement, candidats, brouillons
    rediger-lot.ts       # npm run rediger : fiches rédigées par l'IA d'après leur dossier -> brouillon
    lot.ts               # npm run lot : sources, reprendre, clore (un lot, par script)
    dossier.ts           # npm run dossier -- <mot> : dossier de faits (Littré, TLFi) dans atelier/
    bnf.ts               # npm run bnf : notices BnF, fiches d'auteurs et d'ouvrages
    texte.ts             # npm run texte -- <adresse> : texte brut d'une page (citations, Bailly)
    liste.ts             # npm run liste -- <liste> "<valeur>" : ajoute une langue, une tradition, un thème
    corpus.ts            # npm run corpus : corpus de réflexe des lectures (sources/corpus/), recherche d'un étymon
    lib/corpus.ts        # les œuvres du corpus de réflexe, recherche des passages
    verifier-en-ligne.ts # npm run verifier:en-ligne : entrées du Bailly, citations des lectures
    lib/redaction.ts     # préparation d'une fiche rédigée (typographie, valeurs par défaut)
    lib/lot.ts           # sources.md, remplacements d'un verdict, report des décisions (fonctions pures)
    lib/formes.ts        # formes latines et grecques d'une étymologie, entrées des dictionnaires des étymons
    lib/controles.ts     # contrôles contre le Littré (nature, famille, formes, auteurs nommés)
    lib/en-ligne.ts      # texte d'une page, recherche d'une citation
    lib/atelier.ts       # formats du dossier, du verdict et des sorties des agents
    lib/tlfi.ts          # étymologie du TLFi, par l'API du portail du CNRTL (consultation)
    lib/bnf.ts           # notices d'autorité BnF (API SRU)
    contrat.ts           # npm run contrat : docs/contrat-fiche.md, *.schema.json, consignes/, schémas du workflow
    littre.ts            # npm run littre : télécharge et indexe le Littré local (sources/)
    preparer-fiche.ts    # npm run preparer -- <mot> : étymologie du Littré et son lien
    verifier-fiches.ts   # npm run verifier : contrôles des fiches contre le Littré (signalent)
    lib/littre.ts        # extraction XMLittré, concordance étymon / Littré
    __tests__/           # tests + dépôts de test conformes et fautifs (fixtures/)
  src/
    App.svelte
    main.ts
    generes/             # généré, jamais édité à la main, ignoré par git
      index.json         # { id, mot, statut, sacre } de toutes les fiches
      fiches/et.json     # fiches complètes, par préfixe
      auteurs.json       # auteurs, avec ce qui se calcule (œuvres, mots forgés, lectures…)
      ouvrages.json      # ouvrages, avec ce qui se calcule
    i18n/                # langue de l'application : le seul endroit où elle se choisit
      index.ts           # la langue choisie : messages, grammaire, libellés
      types.ts           # ce qu'une langue doit fournir
      fr.ts              # le français
    lib/
      schema.ts          # schéma Zod : fiche, auteur, ouvrage, candidat, comptes
      types.ts           # types dérivés du schéma
      decoupage.ts       # préfixe de rangement d'une fiche
      fiches.ts          # index embarqué, lots de fiches chargés à la demande
      phrase.ts          # la chaîne mise en phrase (segments), dans la langue de l'application
      etymologie.ts      # sens premier, translittération, formes en italique
      liens.ts           # adresses des pages : mot, auteur, ouvrage
      ouvrages.ts        # ouvrages et adresses de leurs entrées, déduites de l'entrée
      grec.ts            # translittération du grec (adresses du Bailly)
      traditions.ts      # tradition d'une lecture, lectures regroupées par tradition
      texte.ts           # découpage d'un texte : italique, liens vers les fiches, mentions
      mentions.ts        # auteurs et ouvrages cités par une fiche, formes reconnues
      sources.ts         # rédacteurs (IA, Étymon)
      recherche.ts       # normalisation, index
      motDuJour.ts
      stockage.ts        # favoris, paramètres (localStorage, try/catch)
    composants/
      Recherche.svelte, MotDuJour.svelte, Parametres.svelte
      Fiche.svelte, SensPremier.svelte, Etymologie.svelte, Forme.svelte
      TexteRiche.svelte, LectureTraditionnelle.svelte, ListeMots.svelte
      Sources.svelte, Source.svelte, Statut.svelte, Redaction.svelte
      PageAuteur.svelte, PageOuvrage.svelte
    styles/
      global.css
  public/
    icônes (SVG, PNG 192/512, maskable, apple-touch)
  .github/workflows/
    validation.yml       # valider, types, tests, build à chaque push ; publication à la main
```
