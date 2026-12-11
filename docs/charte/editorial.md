## 3. Règles éditoriales des fiches

**Justesse des noms, au service de la vérité.** Étymon rend à chaque mot son nom juste, et
s'écrit de même : chaque mot dans son sens propre, chaque phrase conforme à ce qui est et à ce
que disent les sources, rien de plus. Une phrase qu'il faut relire, ou qui cherche l'effet,
nomme mal. Les règles qui suivent en sont des applications ; en cas de doute, le principe
tranche. Relire chaque phrase avec une question : « que veux-tu dire exactement ? » ; si la
réponse est plus claire que la phrase, écrire la réponse.

### 3.1 Sens premier : au bout de la chaîne
L'étymologie est une **chaîne de maillons**, du plus proche au plus lointain. Le premier
maillon est la **langue source directe** (latin pour un mot hérité, italien pour un emprunt à
l'italien, allemand pour *schizophrénie*, où le mot a été forgé).
Le **sens premier**, affiché seul en tête, est celui du maillon le plus lointain attesté qui
porte un sens (`premier: true` le force ailleurs). Ce n'est pas le premier sens attesté en
français. Dessous, une phrase suit la chaîne du plus proche au plus lointain, sans étiquette :
les liaisons se déduisent des champs (*de*, *forgé par… sur*, *sur le modèle de*).

> **schizophrénie** — « esprit fendu »
> De l'allemand *Schizophrenie*, forgé par Eugen Bleuler (1911), dans *Dementia praecox*,
> sur le grec σχίζω, « fendre », et φρήν, « diaphragme ».

### 3.2 Règle d'arrêt
On ne remonte au-delà de la langue source directe que si cela **ajoute un sens** ou si
l'origine est **débattue**. Un maillon porte :
- une **forme**, dans son écriture d'origine (religio, φρήν, صفر ; reconstruite : *\*extonare*) ;
- des **éléments** (composition : φίλος + σοφία), seuls ou avec la forme qu'ils composent.
  Quand la forme composée existe (φιλοσοφία, *religio*), on découpe **du tout vers les
  parties**, non l'inverse (l'erreur de Descartes) : la forme porte son sens, attesté par une
  source et non déduit des parties, puis chaque élément le sien ; et seulement si les parties
  parlent encore (*re-legere*, oui ; *śāṭān*, non). Quand le mot est forgé sur des éléments
  sans forme composée avant lui (*schizophrénie*, sur σχίζω et φρήν), le sens premier est le
  **sens littéral de ses éléments** (« esprit fendu »), que l'app affiche comme tel
  (« littéralement ») : jamais comme le sens attesté d'une forme qui n'a pas existé. Une
  hypothèse se découpe de même : celles de *religio* en sont la décomposition (*re-* et *legere*,
  ou *re-* et *ligare*), et l'app les affiche une par ligne ;
- ou des **alternatives** : hypothèses **débattues** (la plus suivie en premier, chacune avec
  ses tenants, `selon`), ou double sens **voulu** par l'auteur (*utopie*).

Il peut aussi porter `forge` (qui a forgé le mot, quand, dans quel ouvrage ; plusieurs
auteurs si l'attribution est incertaine), `modele` (calque ou analogie : *altruisme*, sur le
modèle d'*égoïsme*), `personne` ou `ouvrage` (la forme est un nom ou un titre : *algorithme*,
d'al-Khwârizmî ; *algèbre*, du traité *al-jabr*). Un mot forgé en français même (*altruisme*)
ouvre la chaîne par un maillon `français` fait de ses éléments. Un ouvrage qui rapporte une
hypothèse n'en est pas le tenant ; une étymologie purement doctrinale (*religere*
d'Augustin) relève des lectures traditionnelles. Les étymologies écartées, populaires
(*sine cera*) ou savantes (*per-sonare*, Gavius Bassus), vont dans `ecartees`.

### 3.3 Critère de sélection d'un mot
Un mot entre dans le dictionnaire s'il remplit deux conditions :
1. **il est important** : d'usage courant, et porteur de sens dans la vie intellectuelle,
   morale, spirituelle ou sociale ;
2. **son sens premier éclaire ce qu'on dit en l'employant** : sens concret oublié, affaibli
   ou retourné, que le locuteur ignore mais qui reste parlant.

Les simples curiosités (étymologie amusante sur un mot secondaire, comme *banqueroute*)
ne sont retenues que si elles éclairent un mot important, par exemple comme doublet.
Les emprunts plats (*pizza*, *week-end*) sont exclus. **La qualité prime sur la quantité** :
pas d'objectif de volume. **Seul Thibault écarte un mot** : l'agent qui doute d'un
candidat rédige quand même la fiche et lui signale son doute.

### 3.3 bis Mots sacrés
Le profane et le sacré sont distincts. Un mot **sacré par origine**, né dans l'ordre sacré
(*manne*, *sabbat*, *alléluia*, *Pâque*), n'a pas de partie profane : on ne le mesure pas à
ce qui lui est extérieur. Un mot **consacré**, profane à l'origine (*église*, « assemblée des
citoyens » ; *ange*, « messager » ; *baptême*, *religion*), se traite comme les autres : son
sens profane premier est justement ce que le dictionnaire révèle.
- `sacre` : les traditions où le mot est sacré (*sabbat* : juive ; *Pâques* : chrétienne ;
  *manne* : juive et chrétienne). L'agent le pose, Thibault relit.
- La chaîne ne garde que les **formes** : par quelles langues le mot est passé.
- Le **sens en tête** vient du **texte d'origine**, que toutes les traditions du mot reçoivent :
  la lecture `premier`, avec son `sens`, signée (*sabbat* : « il cessa », Genèse 2, 3). Si le
  texte d'origine n'explique pas le mot, c'est le sens du mot dans sa langue, selon un
  dictionnaire de cette langue (*alléluia* : « louez Yah ») : seul ce maillon porte un sens.
- Si les traditions divergent sur le sens même du texte d'origine, il n'y a pas un sens unique
  en tête, mais un sens par tradition, chacun signé de sa lecture `premier` (*manne*, Exode 16,
  15 : « qu'est-ce que c'est ? » selon la Septante et la Vulgate ; « c'est une préparation de
  nourriture » selon Rashi). Diverger dans la lecture seule ne suffit pas : *Pâques*, lu comme
  le passage chez Isidore, garde le sens unique d'Exode 12, 27.
- Pas d'explication : la lecture d'origine en tient lieu ; les autres lectures suivent, par
  tradition, dépliées.
- Deux graphies pour deux traditions, deux fiches (*Pâque*, fête juive ; *Pâques*, fête
  chrétienne). Un sens profané (*sabbat* des sorcières) n'a sa fiche, homonyme et profane, que
  s'il remplit par lui-même le critère du §3.3 : c'est rare, et ce n'est pas le cas du sabbat.
- Le **Nom divin** s'écrit comme le texte l'écrit (*Yah*, YHWH), jamais traduit (« Dieu ») ni
  vocalisé (« Jéhovah », « Yahvé »), ce qui inviterait à le prononcer (Exode 20, 7) ; le validateur
  refuse ces formes. Dans une citation, il reste tel que le texte l'écrit (יהוה). Dans le texte
  d'une lecture, « le Seigneur » est admis : c'est le substitut traditionnel, juif et chrétien,
  qui évite de prononcer le Nom, non une traduction du Nom.
- Un mot sacré n'est tiré ni comme mot du jour ni au hasard : on ne tire pas le sacré comme une
  carte (« ne donnez pas ce qui est saint aux chiens », Matthieu 7, 6) ; on y vient par la recherche.
- Un mot sacré ne se rédige pas en lot, de mémoire : à part, texte d'origine sous les yeux.

### 3.4 Format d'une fiche
- `sens` : sens d'un maillon, entre guillemets français « » (posés par l'app), seulement
  là où il apprend quelque chose (pas pour l'allemand *Schizophrenie*). Pour une forme
  composée attestée, son sens attesté ; pour un mot forgé sur des éléments, le **sens littéral
  de ses éléments** (*schizophrénie* : « esprit fendu »), affiché comme tel (§3.2).
  L'intention de l'auteur va dans l'explication.
- `explication` : une à trois phrases, pas plus (aucune pour un mot sacré, §3.3 bis). Elle doit **dire ce qui s'est perdu,
  affaibli ou retourné** entre le sens premier et l'usage actuel, pas seulement donner le
  sens premier (*religion* : « *religio* nommait d'abord le scrupule qui retient
  d'agir »). Elle n'explique pas une seconde fois le `sens`, déjà affiché juste
  au-dessus ; mais mieux vaut redire le mot juste que le contourner par une périphrase.
  Ton sobre, pas d'emphase, pas de jugement moral. Elle ne présente pas le sens ancien comme le
  « vrai » sens du mot, ni l'usage actuel comme une erreur : elle dit ce qui a changé.
- Texte d'une lecture traditionnelle : il **ne commence pas par le nom de l'auteur**, que la
  citation affichée dessous donne déjà (« _Religio_ viendrait de _religare_… », signé
  « Lactance, *Institutions divines*, IV, 28, 3 »).
- Aucune mise en forme dans les textes : l'app met en italique l'étymon, les formes
  d'origine et la forme légendaire, et pose les liens vers les autres fiches. Un mot étranger
  cité dans un texte est donc une forme de la chaîne (translittération comprise), ou, dans le texte d'une lecture, un mot de sa citation.
- Typographie française : espaces insécables avant `:` `;` `?` `!`, guillemets « ».
