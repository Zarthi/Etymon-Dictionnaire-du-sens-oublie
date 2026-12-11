## 6. Modèle de données

Le contrat de données complet, **généré à partir du schéma**, est dans
`docs/contrat-fiche.md` (lisible) et `docs/fiche.schema.json` (utilisé par VS Code, extension
YAML, pour l'autocomplétion et la vérification pendant la saisie). Après toute modification
de `src/lib/schema.ts` : `npm run contrat` (un test échoue sinon).

### 6.1 Fiche : un fichier YAML par mot (`data/fiches/<initiale>/<préfixe>/<id>.yaml`)

Chaque fiche est un fichier YAML. Le nom du fichier est l'`id` (slug ASCII sans accent,
unique ; suffixe `-2`, `-3`… pour les homonymes). Pour éviter les gros dossiers plats, la
fiche est rangée selon la première lettre puis les deux premières lettres de son `id` :
`data/fiches/e/et/etonner.yaml`, `data/fiches/c/ch/chiffre.yaml`.

Quatre principes gouvernent le modèle :
- **le fond, pas la forme** : les textes sont bruts, sans aucune mise en forme. L'app met
  elle-même en italique les formes de la chaîne et des étymologies écartées, et pose les
  liens vers les autres fiches ;
- **pas de doublon** : rien de ce qui se déduit n'est écrit (étymon reconstruit = il
  commence par `*` ; adresse d'une entrée = déduite de l'ouvrage et de l'entrée, Bailly
  compris ; un doublet se déclare sur une seule des deux fiches ; un champ facultatif à sa
  valeur par défaut ne s'écrit pas) ;
- **chaque champ a un seul sens, un seul rédacteur et une vérification** : l'IA n'écrit que
  le contenu (`docs/consignes/redaction.md`) ; les scripts écrivent le statut, la rédaction et
  les sources ; ce que rien ne vérifie, l'IA ne l'écrit pas ;
- **neutre ou texte, jamais les deux** : un champ est soit neutre (identifiant, forme d'origine,
  langue, date, référence : le même dans toute langue de l'application), soit du texte en français
  (sens, explication, texte d'une lecture, description, raison). C'est ce qui permettra un jour un
  calque de textes par langue sur le même noyau (§4.2).

Les champs, leur type et leurs règles sont décrits dans `docs/contrat-fiche.md` (généré, à
jour par construction). Exemples complets : `data/fiches/r/re/religion.yaml` (origine
débattue, lectures traditionnelles), `data/fiches/s/sc/schizophrenie.yaml` (composition, mot
forgé), `data/fiches/c/ch/chiffre.yaml` (filiation, doublet). Points à retenir :

| Champ | Écrit par | Vérifié par |
|---|---|---|
| `mot`, `etymologie`, `explication`, `ecartees`, `incertain`, `doublets`, `famille`, `renvois`, `tradition.renvois`, `themes` | IA (`npm run rediger`) | validateur ; Littré (`npm run verifier`) ; à la main (Gaffiot, Bailly, TLFi) ; Thibault |
| `nature` | script, tirée du Littré ; IA pour un mot absent du Littré | contrôle contre le Littré |
| `sources` | `npm run rediger -- --dossier` (entrées consultées du dossier), ou à la main | validateur (adresse déduite), `npm run verifier:en-ligne` (Bailly) |
| `redaction`, `statut` | `npm run rediger -- --dossier` (`brouillon`) ; `validee` : Thibault seul | validateur |
| `tradition.lectures` | passe à part, texte source sous les yeux (§4.7) | `npm run verifier:en-ligne` (citation mot pour mot) |
| `historique` | Thibault ou l'agent qui corrige | validateur |

- `redaction` : qui a rédigé la fiche, `{ par: IA | Étymon, detail, reflexion? }` (le modèle
  d'IA et son niveau de réflexion : « DeepSeek Flash »), affichée une fois en
  pied de fiche. Une contribution de Thibault ou d'un lecteur s'y ajoute (`par: Étymon`),
  avec une note d'`historique` « corrigée le … ». La simple validation n'y figure pas.
- `statut` : `a-verifier` (ancienne fiche rédigée de mémoire, s'il en reste ; mention
  « Étymologie non vérifiée » ; aucune fiche nouvelle n'y entre) |
  `brouillon` (rédigée d'après son dossier, « En relecture ») | `validee` (par Thibault). Le mot du jour
  est tiré parmi toutes les fiches non sacrées (§3.3 bis), quel que soit leur statut.
- **Auteurs** (`data/auteurs/<id>.yaml`) et **ouvrages** (`data/ouvrages/<id>.yaml`) ont leur
  fiche et leur page, avec le même socle éditorial. Un auteur : `nom` usuel, `nomComplet`,
  dates (exactes ou approximatives), `description` qui le situe (200 caractères), `traditions`
  (celles dans lesquelles il parle ; il signe alors des lectures), `cite`. Un ouvrage : `titre`, `abrege`, `titreOriginal`, `auteur`,
  `date`, `edition` réellement consultée, `licence`, `texte` ou `modeleEntree`, `description`.
  Ce qui se calcule (œuvres, mots forgés, hypothèses défendues, lectures, mots issus d'un nom
  ou d'un titre) n'est jamais écrit : l'assemblage le produit. Un ouvrage n'est citable que
  s'il a sa fiche ; on ne crée la fiche que d'un auteur ou d'un ouvrage réellement cité.
  Source des faits (noms, dates, éditions) : **data.bnf.fr**.
- **Liens vers les auteurs et ouvrages dans les textes** : aucun balisage. L'app reconnaît,
  dans l'explication, les étymologies écartées et les lectures, les noms des auteurs et les
  titres des ouvrages **que la fiche cite déjà** (tenants, créateurs, noms et titres de la
  chaîne, écartées, lectures ; jamais les dictionnaires des sources), écrits tels quels,
  la forme la plus longue d'abord, à la première occurrence. Formes reconnues : le nom usuel
  et `cite` pour un auteur (l'élément d'entrée de sa notice BnF, retenue ou variante :
  Bleuler, Comte, More) ; le titre, l'abrégé et le titre d'origine pour un ouvrage. Une forme
  qui, dans une fiche, désignerait deux pages est refusée ; `npm run verifier` signale un
  auteur nommé dans un texte sans que la fiche le cite.
- Piège YAML : une valeur commençant par `*` est un alias YAML, et `: ` dans une valeur
  casse la lecture. Ces valeurs sont toujours entre guillemets (`"*extonare"`) ;
  `npm run rediger` s'en charge.

Au build, `scripts/assembler-fiches.ts` produit à partir de toutes les fiches (l'app signale
celles qui ne sont pas validées) :
- `src/generes/index.json` : `{ id, mot, statut, sacre }` de chaque fiche (`sacre` seulement
  pour un mot sacré), pour la recherche, le mot
  du jour et le mot au hasard ;
- `src/generes/fiches/<préfixe>.json` : les fiches complètes par préfixe de deux lettres,
  doublets rendus symétriques, chargées à la demande et mises en cache pour le hors ligne.

Ces fichiers générés ne sont pas versionnés. L'IA ne les modifie jamais : elle modifie
les fiches YAML.

### 6.2 Validation du format (`scripts/valider-fiches.ts`)

La validation est un point central du projet. Elle se fait avec **Zod** (schéma typé,
qui fournit aussi les types TypeScript de `src/lib/types.ts`), après lecture du fichier
avec la bibliothèque `yaml`. Elle est exécutée :
- à la demande : `npm run valider` ;
- avant chaque build (le build échoue si une fiche est invalide) ;
- en pre-commit (`simple-git-hooks`) ;
- en CI (GitHub Actions) sur chaque push.

Chaque erreur indique le fichier, le champ et la règle enfreinte. Les règles sont écrites
dans `scripts/lib/validation.ts` (fonctions pures, testées une à une) ; le schéma de
référence est `src/lib/schema.ts`, et sa description complète `docs/contrat-fiche.md`.

Règles au-delà de la structure :
- `id` (nom de fichier) unique, en ASCII minuscule sans accent, cohérent avec `mot`, rangé à
  son emplacement (`e/et/etonner.yaml`) ;
- `renvois` et `tradition.renvois` : fiche existante ou candidat à faire ; `tradition.renvois`
  est à sens unique ;
- `doublets` et `renvois` : relation déclarée d'un seul côté ; un doublet vise une fiche
  existante ; un renvoi
  n'est ni un doublet ni un mot de la famille ;
- pas d'`url` qui se déduit de l'entrée ;
- toute référence (auteur, ouvrage, doublet, renvoi) vise une fiche existante ;
- `etymologie` : un maillon a une forme, des éléments, ou des alternatives (au moins deux) ;
  le maillon du sens premier porte un sens ; translittération seulement pour une écriture ni latine ni grecque,
  et alors obligatoire ; des tenants (`selon`) seulement pour une origine débattue ;
- lecture traditionnelle : une seule voix, `auteur` écrit seulement s'il ne se déduit pas de
  l'œuvre, tradition précisée seulement si un auteur en a plusieurs, `hypothese` parmi les
  formes d'origine ; `traditions` sur une œuvre seulement si elle n'a pas d'auteur ;
- mot sacré : pas d'explication, pas de sens de chaîne (sauf celui de la langue sacrée faute de
  lecture `premier`), lecture `premier` reçue par toutes ses traditions, ou une par tradition
  quand elles divergent sur le sens du texte d'origine (§3.3 bis ; le validateur suivra) ;
- `explication` : 1 à 3 phrases, 300 caractères maximum (éviter les abréviations suivies
  d'un point, comptées comme fins de phrase) ;
- typographie française : guillemets « » (jamais " "), espace insécable avant `:` `;` `?` `!` ;
  les sens sans guillemets (l'app les ajoute) ;
- un mot qui a une fiche ne figure plus dans les candidats (§6.4).

### 6.3 Comptes (`data/comptes.json`)

```json
{ "date": "2026-10-01", "type": "cout", "categorie": "domaine", "libelle": "Nom de domaine", "montant": 12.00, "justificatif": null }
```

`type` : `"don"` | `"cout"` | `"remuneration"` | `"impot"`. Les dons sont regroupés par mois.
Ce fichier est validé par le même script (schéma Zod, dates ISO, montants positifs).

### 6.4 Candidats (`data/candidats/<initiale>.yaml`)

Mots envisagés qui n'ont pas encore de fiche, une liste par initiale sans accent :

```yaml
- { mot: ennui, statut: a-faire }
- { mot: essorer, statut: sans-source, raison: Aucune source fiable accessible. }
- { mot: express, statut: ecarte, raison: Emprunt plat, hors critère §3.3. }
```

- `statut` : `a-faire` | `sans-source` (aucune source fiable accessible) | `ecarte` (hors
  critère §3.3). `raison` est obligatoire pour les deux derniers : on garde la trace des
  mots écartés et pourquoi.
- Quand une fiche est créée, le mot est **retiré** des candidats (le validateur le vérifie).

### 6.5 Travail par lots et suivi (`npm run etat`)

La base est rédigée par lots de 12 à 15 mots, un commit par lot (`data: 12 fiches brouillon (c, e)`).
Pour ne jamais parcourir toute la base, l'agent interroge `npm run etat` :
- `npm run etat` : résumé (fiches par statut, candidats par statut, conformité) ;
- `npm run etat -- candidats 15` : les 15 prochains mots à traiter ;
- `npm run brouillons` : mots en brouillon à relire, avec leur chemin et leur incertitude.

L'app (en développement comme en production) affiche toutes les fiches, avec leur
mention de statut.

**Chaîne de rédaction** (`docs/methode.md` §3 ; compétence `/etymon-lot <mot>…` dans une session
neuve ; agents `.claude/agents/etymon-*.md` ; le Littré local se télécharge une fois : `npm run littre`,
dans `sources/`, hors du dépôt). On rédige d'après les sources, jamais de mémoire ; tout se fait dans
`atelier/`, et `data/` et `docs/` ne bougent qu'à la clôture :
1. `npm run lot -- sources <mots>` : par script, `atelier/<id>/sources.md` (Littré, TLFi, entrées du
   Lewis & Short et du Bailly pour les formes d'origine, corpus de réflexe).
2. **Rédacteur** (DeepSeek Flash) : dossier, fiche et lectures traditionnelles (étape à part, texte source sous les
   yeux) dans `atelier/<id>/`, références à créer dans `atelier/references.json`, décisions dans
   `atelier/decisions.md` (`docs/consignes/redacteur.md`).
3. **Relecteur** neuf (DeepSeek Flash) : un verdict par mot, avec un `remplacement` quand il sait la phrase
   (`docs/consignes/relecture.md`).
4. `npm run lot -- reprendre <mots>` : par script, applique les remplacements ; le rédacteur n'est
   repris que pour `atelier/a-reprendre.md`.
5. **Vérificateur** (DeepSeek Flash) : seulement les remarques appliquées et les lectures.
6. `npm run lot -- clore <mots>` : écrit les fiches en `brouillon` (sources tirées du dossier, mots
   retirés des candidats, mot écarté par Thibault refusé), crée les auteurs et ouvrages d'après leur notice
   BnF, reporte les décisions en tête de `docs/decisions.md`, régénère le contrat, lance
   `verifier:en-ligne` (citations mot pour mot), `verifier` (contrôles : nature, famille, formes
   d'origine, auteurs nommés ; ils signalent, ils ne bloquent pas), `valider` et les tests. Puis un
   commit par lot ; Thibault valide ensuite les brouillons.

Les commandes d'une étape se lancent aussi seules : `npm run dossier -- --consulter <mot>`,
`npm run texte -- <adresse>` (Bailly : `bailly:φρήν` ; latin : Lewis & Short ou Georges, Gaffiot dans le
navigateur), `npm run bnf`, `npm run rediger -- atelier/<id>/fiche.json --essai`.

`npm run rediger` n'écrit une fiche que d'après son dossier (`--dossier`). Aucun script ne fait
passer une fiche en `brouillon` par concordance avec le Littré : `npm run verifier` contrôle et
signale, il ne change ni le statut ni les sources. Ces contrôles ne voient que l'étymon, pas le
`sens` ni l'explication : la relecture reste nécessaire, et les étymologies du Littré sont
parfois dépassées (§5).
