# Étymon : Dictionnaire du sens oublié

Ce fichier est le cadrage de référence du projet. Lis-le entièrement avant toute action.
Tu travailles avec Thibault, ingénieur systèmes (SysML/MBSE), sous Windows 11, dans VS Code.
Réponds toujours en français. Sois concis et précis. Quand un choix n'est pas
tranché ici, ne t'arrête pas : décide, applique, et note la décision et sa raison dans
`docs/decisions.md`, que Thibault relit. Ce qui lui est réservé attend sa décision : valider
une fiche, écarter un mot, changer un principe de ce cadrage.

---

## 1. Vision

Étymon est un dictionnaire minimaliste qui donne, pour chaque mot français, son **sens premier
étymologique** : l'étymon dans sa langue source directe, le sens de cet étymon, et une courte
explication de ce que ce sens révèle ou de ce qui s'est perdu.

**Ce que « sens premier » veut dire.** Premier dans le temps : le sens le plus ancien que les
sources atteignent, établi par la philologie. Ce n'est ni le sens principiel du mot, ni son
« vrai sens ». *Étymon* vient du grec ἔτυμος, « vrai » (Bailly), et pour les Anciens l'étymologie
était l'origine des mots « quand la force du mot est recueillie par l'interprétation » (Isidore,
*Étymologies*, I, 29, 1) : ils y cherchaient la vérité du mot, la philologie n'y cherche que son
histoire. Étymon donne l'histoire, qu'il peut établir par ses sources ; ce qu'une tradition lit
dans un mot, elle le dit par ses propres textes, cités (§4.7). L'app ne prête jamais au mot un
« vrai sens » qui lui serait propre.

Ce n'est PAS un dictionnaire étymologique complet. Les ouvrages existants (Robert historique,
TLFi, Bloch & Wartburg) noient l'étymon dans l'histoire complète du mot. Étymon fait l'inverse :
une fiche courte, lisible en dix secondes, sans surcharge.

Exemple de fiche cible :

> **Étonner** — du latin populaire *\*extonare* : « ébranler comme d'un coup de tonnerre ».
> Le mot désignait un ébranlement violent ; il ne dit plus qu'une surprise.

Autres exemples de mots parlants : *ennui* (latin *in odio esse*, « être un objet de haine »), *chétif*
(latin *captivus*, « prisonnier »), *chiffre* (arabe *ṣifr*, « vide »), *merci* (latin
*merces*, « salaire, récompense »), *critique* (grec *kritikós*, « capable de discerner »).

## 2. Principes non négociables

1. **Fiabilité avant tout.** Une étymologie fausse détruit la valeur de l'app. On ne
   rédige **jamais de mémoire** : une fiche s'écrit d'après son dossier de sources (§6.5) et
   n'affirme rien qui n'y soit. Une source n'est citée que si elle a réellement été consultée.
   Le statut `a-verifier` (« Étymologie non vérifiée ») ne sert plus qu'à d'anciennes fiches
   rédigées de mémoire, s'il en reste, jusqu'à leur reprise d'après un dossier. Attention aux étymologies populaires
   (*sincère* « sans cire »), nombreuses sur les mots « parlants ».
   Une étymologie douteuse est signalée (`incertain: true`) ; une origine débattue est
   présentée avec toutes ses hypothèses et leurs tenants (alternatives de la chaîne).
2. **Simplicité.** Une seule chose bien faite. Pas de fonctionnalité non listée ici sans
   accord explicite. Pas de bibliothèque lourde quand quelques lignes suffisent.
3. **Deux ordres, sans confusion ni rang : l'histoire et la tradition.** L'histoire du mot vient
   en tête parce que c'est ce que l'app établit elle-même, par ses sources ; ce n'est pas un
   rang. La tradition ne parle que par ses textes cités (§4.7), dans sa rubrique, signalée sur
   chaque fiche qui en a, toujours visuellement distincte de l'étymon, toujours sourcée. Elle est
   repliée par réserve, et s'ouvre d'un geste, non parce qu'elle vaudrait moins ; dépliée pour un
   mot sacré, dont elle donne le sens même (§3.3 bis).
4. **Transparence.** Les fiches, les comptes et les corrections sont des données publiques
   et versionnées dans le dépôt.
5. **L'IA n'intervient pas dans l'app.** Elle sert uniquement en amont, dans des scripts
   de préparation des fiches, que Thibault relit avant validation. L'app affiche toutes les
   fiches, mais signale clairement celles qui ne sont pas validées (« Étymologie non
   vérifiée », « En relecture »). Aucun appel réseau ni serveur.
6. **Toute fiche que tu rédiges est `brouillon`** (rédigée d'après son dossier) tant que
   Thibault ne l'a pas validée lui-même.
7. **La qualité, non la quantité** (principe traditionnel). Peu de champs, une page lisible
   en dix secondes, pas de liste interminable, une notice d'autorité (BnF) plutôt qu'une
   encyclopédie. Aucun champ ne sert à tout dire : il dit ce qui situe ou ce qui dévoile.

- 3. Règles éditoriales des fiches → docs/charte/editorial.md (~2140 j)

- 4. Fonctionnalités → docs/charte/fonctionnalites.md (~1874 j)

## 5. Sources autorisées

| Usage | Source | Statut |
|---|---|---|
| Base textuelle | **Littré** (1864-1873, supplément 1878) | Domaine public. Vérifier la licence de la version numérique utilisée (ex. XMLittré). Étymologies parfois dépassées : à recouper. |
| Sens des étymons latins | **Gaffiot** (1934) | Domaine public. Autorisé ; son édition en ligne (gaffiot.fr) ne se consulte pas par script. |
| Sens des étymons latins, interrogeable | **Lewis & Short** (1879, sur Perseus) ou **Georges** (1913) | Domaine public. Consultés en ligne, un mot à la fois, quand le Littré et le TLFi ne glosent pas l'étymon. Fiche d'ouvrage à créer (BnF) avant la première citation. |
| Sens des mots hébreux (mots sacrés, §3.3 bis) | **Gesenius** et **Brown-Driver-Briggs** (1906) | Domaine public. Le lexique de la langue sacrée, quand le texte d'origine n'explique pas le mot. Fiche d'ouvrage à créer (BnF) avant la première citation. |
| Sens des étymons grecs | **Bailly** (1895) | Domaine public |
| Source de faits | **TLFi / CNRTL** | Non libre. On en tire des faits : l'usage d'aujourd'hui (plan des sens), les étapes datées du sens, l'étymologie admise. Jamais sa rédaction recopiée : un fait n'est pas protégé, une rédaction l'est. Pour un mot absent du Littré (postérieur à 1872), le TLFi, notre source la plus récente, suffit à vérifier l'étymon (avec le Bailly ou le Gaffiot pour les éléments). |
| Lecture traditionnelle | Isidore de Séville (*Étymologies*), Varron, Platon (*Cratyle*), Pères, saint Thomas, Guénon (domaine public en France depuis 2022 ; attention aux éditions annotées) | Domaine public |
| Auteurs et ouvrages (noms, dates, éditions) | **data.bnf.fr** (catalogue de la BnF) | Licence ouverte. Notice d'autorité (de personne, ou d'œuvre), citée comme source de la fiche d'auteur ou d'ouvrage (`{ ouvrage: bnf, entree: cb… }`). Un ouvrage sans notice d'œuvre (Gaffiot, Bailly) reste sans cette source. Relevé par l'API SRU du catalogue (catalogue.bnf.fr/api/SRU). |
| Éditions numériques | **Gaffiot 2016** (gaffiot.fr) et **Bailly 2020** (bailly.app), révisions de Gérard Gréco | CC BY-NC-ND 4.0 et droit des bases de données. **Consultation en ligne uniquement**, un mot à la fois : jamais téléchargées, extraites ni recopiées. Formuler le `sens` soi-même plutôt que reprendre leur glose mot pour mot. Seul le Littré (XMLittré, CC BY-SA) peut être utilisé en local. |
| Rédaction (champ `redaction`, pas une source) | **IA** (`par: IA`, `detail` = modèle) ou **Étymon** (`par: Étymon`, contribution de Thibault ou d'un lecteur via Critique) | Dit qui a rédigé, par transparence. Ne remplace jamais un ouvrage consulté pour la lecture profane. |
| **Interdit comme source** | Wiktionnaire | Qualité inégale. Éventuellement une piste pour trouver un doublet, jamais cité. |
| **Interdit** | Robert historique, Bloch & Wartburg, FEW | Non libres. Pas de recopie. |

- 6. Modèle de données → docs/charte/donnees.md (~3190 j)

## 7. Stack technique

- **Svelte 5** (runes : `$state`, `$derived`, `$props`) + **TypeScript** + **Vite**.
- **PWA** via `vite-plugin-pwa` : installable, hors ligne complet, index et lots de fiches (générés) mis en cache.
- Données : `yaml` (lecture des fiches), **Zod** (validation et types).
- Recherche : normalisation maison ; **MiniSearch** uniquement si la tolérance aux fautes
  est demandée et que le coût reste faible.
- **Aucun backend, aucune base de données, aucun appel réseau** dans l'app.
- Pas de React, pas d'Angular, pas de framework CSS lourd (Tailwind, Bootstrap). CSS
  maison, sobre, typographie serif pour les fiches, thème clair/sombre suivant le système.
- Hébergement statique sur GitHub Pages. `.github/workflows/validation.yml` valide chaque push,
  sur toute branche ; `publication.yml` publie à la main, depuis `main` seulement, après la même
  validation. Dependabot propose les mises à jour une fois par mois, groupées.
- **Langue de l'application** (`src/i18n/`) : le seul endroit où elle se choisit
  (`src/i18n/index.ts`). Chaque langue fournit trois parts : les **messages** de l'interface
  (catalogue typé, avec les accords : « Lecture traditionnelle » / « Lectures traditionnelles ») ;
  une **grammaire** (pattern Strategy : « du latin », élisions, guillemets, deux-points,
  énumérations, dates) ; des **libellés** pour les valeurs des listes fermées, dont les identifiants
  ne changent pas. La phrase de la chaîne est composée par une fonction pure (`src/lib/phrase.ts`,
  pattern Builder), qui produit des segments que `Etymologie.svelte` affiche sans rien composer.
  `index.html` et le manifeste prennent aussi leurs textes dans `src/i18n/`. Seul le français
  existe ; une autre langue fournirait un module de même forme que `fr.ts`, vérifiée par TypeScript.
- Prévu plus tard : migration vers **Astro** (une page statique par mot pour le
  référencement) en réutilisant les composants Svelte tels quels, et **Capacitor** pour
  les stores. Garder les composants indépendants du routage pour faciliter ce passage.

- 8. Structure du projet → docs/charte/structure.md (~1514 j)

## 9. Conventions

- Code, commentaires, commits, noms de fichiers et de variables en **français**
  (sauf mots-clés et API).
- Un composant = un fichier, styles isolés dans le composant.
- Pas de code mort, pas d'abstraction anticipée.
- Aucun texte affiché en dur dans un composant : il passe par `src/i18n/` (un message, une règle
  de grammaire, un libellé). Une phrase composée de morceaux se compose dans une fonction pure de
  `src/lib`, jamais dans le gabarit d'un composant.
- Ne jamais parcourir toute la base de fiches : utiliser `npm run etat` et ouvrir
  seulement les fiches concernées (`data/fiches/<initiale>/<préfixe>/<id>.yaml`).
- Commits petits et explicites (`feat: recherche par mot`, `data: 10 fiches brouillon`).
- Branches : Thibault étant seul sur le projet, le travail se fait **sur `main`**, par commits
  et fusions **locaux** ; pas de pull request. L'agent pousse sur `main` après `npm run valider`
  et les tests. Une branche de travail reste possible pour un chantier risqué, fusionnée en local.
- Tests (Vitest) : le script de validation lui-même (fiches valides et invalides de test
  dans `scripts/__tests__/`), plus des tests unitaires sur `recherche.ts` et `motDuJour.ts`.
- Optimise l'usage des tokens : utilise **rtk** (rust token killer) pour les actions qui
  le nécessitent.

## 10. Ce que tu ne fais jamais

- Citer une source qui n'a pas réellement été consultée, ou rédiger une fiche de mémoire.
- Citer le Wiktionnaire comme source, ou recopier du texte du TLFi, du Robert ou de
  Bloch & Wartburg.
- Marquer une fiche `validee` : seul Thibault le fait.
- Ajouter une fonctionnalité, une dépendance ou un service externe non listés ici sans
  demander.
- Ajouter un backend, un appel réseau ou un appel à une IA dans l'app.
- Mélanger étymologie historique et lecture traditionnelle dans un même champ.
- Lancer un modèle d'IA coûteux (Opus, Sonnet, GPT ou tout modèle américain cher) : la rédaction
  tourne sur un modèle économique (**DeepSeek Flash**), sans exception, et le coût estimé d'un lot
  est annoncé à Thibault **avant** de le lancer. Un modèle plus cher ne se choisit jamais de soi-même.

## 11. Travail en cours

La v1 (§4.1) est construite ; le modèle de données a été éprouvé sur des cas fondamentaux
(`docs/modele-v3.md`, `docs/cas-epreuve-traditions.md`, `docs/cas-epreuve-sacre.md`).
La rédaction autonome suit **`docs/methode.md`** : sources d'abord, tri, relecture critique,
affinage entre deux lots ; ses ajustements sont notés dans `docs/journal-methode.md`, les
décisions prises à la place de Thibault dans `docs/decisions.md`. Deux pilotes, puis, le 2026-10-04 et le 2026-10-05, une relecture critique du
projet, la reprise par la méthode actuelle de toutes les fiches antérieures à elle (mots sacrés
compris) et seize lots par familles (lots 3 à 18) : 170 fiches en brouillon, toutes à relire et
valider par Thibault. Prochaine étape : la relecture des brouillons et du journal des décisions
par Thibault ; puis continuer par lots (candidats : `npm run etat -- candidats`).
À chaque étape, dis brièvement ce que tu as fait et ce qui reste à décider.
