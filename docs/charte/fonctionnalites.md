## 4. Fonctionnalités

### 4.1 Version 1 (à construire maintenant)
- Recherche d'un mot (normalisation : minuscules, accents ignorés ; tolérance aux fautes
  légère si peu coûteuse).
- Affichage de la fiche.
- Mot du jour (déterministe à partir de la date, identique pour tous).
- Mot au hasard. Ni l'un ni l'autre ne tire un mot sacré (§3.3 bis).
- Liens entre mots, chacun à un seul endroit selon sa raison :
  - un lien qui s'explique en une phrase va dans l'**explication** (l'app lie tout mot qui a
    une fiche : « Bleuler renommait la démence précoce ») ;
  - **« Voir aussi »** (`renvois`) : notions voisines **du même ordre**, sans racine commune
    (*schizophrénie* → *délire*, *folie*), déclarées d'un seul côté, affichées des deux, trois
    au plus ;
  - **vers la tradition** (`tradition.renvois`) : mots que la tradition a lus et où elle parle
    de ce dont traite celui-ci (*schizophrénie* → *obsession*), deux au plus, à sens unique,
    affichés dans la rubrique « Lectures traditionnelles » (§4.7) : « voir *obsession* », sans
    phrase qui lui prête rien.
  Un renvoi peut viser un **candidat à faire** : l'app ne l'affiche qu'une fois la fiche écrite ;
  vers la tradition, qu'une fois cette fiche pourvue de lectures (le lien promet que la
  tradition y parle).
  L'IA les écrit comme le reste de la fiche ; Thibault les relit à la validation.
- Paramètres, contenant les entrées grisées « en construction » décrites ci-dessous.
- Hors ligne complet (PWA installable).

### 4.2 Versions suivantes (prévoir la structure, ne pas coder sans accord)
- Favoris (stockés sur l'appareil).
- Parcours par racine : tous les mots issus d'un même étymon.
- **Doublets** : mots issus du même étymon par deux voies (*hôtel* / *hôpital*,
  *poison* / *potion*, *chiffre* / *zéro*). Doit être présenté de façon très claire.
- Listes de mots par thème (champ `themes` sur chaque fiche).
- Partage d'une fiche (lien, éventuellement image).
- **Évolutions conçues, à ne pas coder sans accord** : leur conception est dans
  `docs/evolutions/` (visible sur le dépôt), où elle se discute et se tient à jour, pas ici :
  - **les dictionnaires ouverts** (hébreu, arabe), voilés par défaut, ouverts d'un geste ; avec les
    pages de racine ;
  - **la langue de l'application** : l'architecture y est prête (§7) ;
  - **la Quête** : un mode pour la découverte des sens sacrés, qui ouvre une langue qui ne se parle
    pas et la lecture du lecteur.

### 4.3 « Merci » (financement)
Bouton de don, volontairement discret, placé dans les paramètres. Nommé **Merci**
(latin *merces*, « salaire, récompense »). C'est un don, jamais un achat : personne n'y est
obligé, et il ne débloque **absolument aucune** fonctionnalité ; tout est offert à tous. En v1 : bouton grisé « en construction ».
À terme, une page publique de comptes, calculée depuis `data/comptes.json` : total reçu,
coûts par catégorie (hébergement, domaine, comptes développeur), rémunération, impôts et
cotisations, solde, historique ligne par ligne. Dons regroupés par mois (anonymat).
La page des coûts peut être active dès la v1, même sans dons.

### 4.4 « Critique » (retours utilisateurs)
Formulaire de remontée, nommé **Critique** (grec *kritikós*, « capable de discerner »).
Accessible depuis chaque fiche (remarque rattachée au mot) et depuis les paramètres
(proposer un mot absent). Champs : type (erreur / précision / source / mot à proposer /
autre), texte, source facultative, e-mail facultatif. En v1 : bouton grisé « en
construction ». Le mécanisme d'envoi (service de formulaire ou fonction serverless) sera
choisi plus tard. Prévoir : anti-spam par champ piège, envoi différé hors ligne, mention
RGPD si e-mail collecté. Une fiche corrigée suite à une Critique porte une mention
« corrigée le … ».

### 4.5 Sources affichées
Chaque fiche affiche discrètement ses sources (voir §5).

### 4.6 Thèmes
Champ `themes` (liste fermée : `data/themes.json`) sur chaque fiche : le domaine où le mot
s'emploie aujourd'hui (*étonner* : émotions, non météo), un ou deux. Affiché sur la fiche à côté
de la nature (« nom féminin · esprit, santé »), il servira aussi aux listes thématiques.
Aucune liste fermée (thèmes, langues, traditions) n'est exhaustive d'avance : elles grandissent
avec les mots, par `npm run liste` seulement, selon `docs/methode.md` (§7 bis).

### 4.7 Lecture traditionnelle
Champ `tradition` : une seule rubrique, « Lectures traditionnelles », sur toutes les fiches.
Elle contient les lectures du mot (`tradition.lectures` : liste de `{ texte, citation, auteur,
hypothese?, sources }`), ou, pour un mot que la tradition n'a pas lu, les mots où elle parle
(`tradition.renvois`, §4.1) ; ou les deux.
Sens donné au mot par une doctrine traditionnelle (Pères de l'Église, scolastique, Isidore
de Séville, Talmud, Guénon…), quand il diffère de l'étymologie historique ou la complète.
- **Les traditions sont distinctes et jamais mêlées** (liste fermée : `data/traditions.json`,
  que l'agent étend quand une voix parle dans une tradition absente ; Thibault retire à la
  relecture ce qui n'a pas lieu d'être).
  Un auteur porte les `traditions` dans lesquelles il parle ; la tradition d'une lecture se
  déduit de son auteur, et ne s'écrit (`tradition`) que s'il en a plusieurs (Guénon). Les
  lectures s'affichent regroupées par tradition. Exemple :
*religion*, hypothèses *relegere* (Cicéron) et *religare* (Lactance) ; la lecture de
Lactance vise *religare* (`hypothese`) et dit ce qu'en tire la doctrine, sans le répéter.
- **La tradition doit avoir lu le mot lui-même**, pas la chose qu'il désigne aujourd'hui :
  aucun auteur traditionnel n'a lu *schizophrénie* (1911). Rapprocher un mot moderne d'une
  notion traditionnelle serait une interprétation libre ; la tradition se place sur les mots
  qu'elle a réellement lus (*obsession*, *lunatique*, *énergumène*…). Le mot moderne y mène
  par un simple lien, sous le même titre : « Lectures traditionnelles · voir *obsession* ».
- Toujours signalée sur la fiche qui en contient, **repliée par défaut** sous un intitulé
  qui nomme les traditions (« Lectures traditionnelles · juive, chrétienne ») ; un clic la
  déplie. Option « Déplier les lectures traditionnelles » dans les paramètres, mémorisée
  sur l'appareil.
- Toujours sous un titre propre, avec l'auteur cité, visuellement distincte de l'étymon.
- **La voix d'une lecture se déduit de l'œuvre citée** : son auteur, ou, sans auteur, l'œuvre
  elle-même (l'Écriture, qui signe seule : « Vulgate, Apocalypse 12, 9 »). `auteur` ne s'écrit
  que pour une parole rapportée par l'œuvre d'un autre (Resh Lakish dans le Talmud, Varron chez
  Augustin). Une œuvre sans auteur porte ses `traditions` ; une traduction de l'Écriture
  (Vulgate, Septante) est une œuvre sans auteur, distincte du texte original.
- Chaque lecture cite le texte original (`citation`) d'une seule voix, avec le passage et
  l'adresse d'un texte en ligne libre. `npm run verifier:en-ligne`
  y cherche la citation mot pour mot : une citation introuvable est une erreur.
- Les lectures se rédigent **dans une passe à part, le texte source sous les yeux**, jamais
  de mémoire ni dans les lots de rédaction. Elles partent d'un **corpus consulté par réflexe**
  (`npm run corpus` : Isidore, Jérôme, Rashi, Augustin, Thomas d'Aquin ; `docs/methode.md` §7 bis), qui est un plancher,
  jamais une limite : tout autre auteur traditionnel qui a lu le mot se cherche aussi.
- Jamais une interprétation libre : uniquement des sources précises.
