# Neuf couacs sur une refonte de site en une soirée, et ce qui les a permis

Post-mortem de la refonte de `lefouzebreizh.github.io` (session du 2026-09-09,
17h18 → 21h17). Neuf problèmes, dont trois qui reviennent au fond au même
défaut de méthode : la largeur d'écran testée n'était pas la largeur d'écran
réelle. Horodatages tirés de `git log` (précis) et des messages de la
conversation (à la minute près).

## Ce qui s'est passé, dans l'ordre

### 1. Le titre « Lefouzebreizh » débordait sur mobile avec la nouvelle police
**Quand** : pendant la construction initiale (~17h20), détecté et corrigé
avant tout déploiement, dans le même passage de travail.
**Temps perdu** : nul en pratique — repéré par le test mobile-first prévu par
la consigne elle-même, avant que quiconque le voie.
**Pourquoi ça a pu arriver** : la police « Unbounded » a été choisie pour son
caractère, puis appliquée directement au mot de marque « Lefouzebreizh » (13
caractères) sans estimer sa largeur réelle dans cette police — plus large
qu'un grotesque classique. Le `clamp()` de taille de police avait été réglé
par analogie avec l'ancienne police, pas mesuré pour ce mot précis.
**Détecté par** : moi, test mobile-first (320/375/390px) avant toute
livraison.

### 2. Les captures d'écran dans les cartes « Réalisations » étaient rognées sur les côtés
**Quand** : même passage initial (~17h25), même sort : corrigé avant
livraison.
**Temps perdu** : nul.
**Pourquoi** : le cadre du mockup téléphone avait un ratio (9/17) plus
« haut » que les captures réelles (0,48 et 0,62) ; `object-fit: cover` centre
le rognage horizontalement par défaut, ce qui coupait le texte collé au bord
gauche des deux captures. Le ratio du cadre avait été choisi pour l'esthétique
« écran de téléphone », sans le confronter aux dimensions réelles des images
qu'il allait contenir.
**Détecté par** : moi, même test.

### 3. Le nom du produit coffre-fort a été deviné, et deviné faux deux fois
**Quand** : avant le premier push (18h15 environ). D'abord nommé « Le Coffre »
(déduit du nom de dossier `le-coffre`), puis « Le Tiroir Secret » (déduit
d'une étiquette visible dans une capture d'écran réelle et d'un PDF fourni),
corrigé en « Mon Tiroir Secret » sur interruption directe de l'utilisateur.
**Temps perdu** : nul en ligne (jamais publié sous les deux mauvais noms),
mais deux cycles de correction évitables dans la même session.
**Pourquoi ça a traîné** : le nom exact d'un produit n'est pas quelque chose
qu'on déduit correctement à partir de signaux indirects — un nom de dossier
technique, une étiquette d'interface (qui peut être un sous-titre, pas le nom
complet), ou la prose d'un document tiers. Le bon réflexe — demander le nom
exact une fois — n'a jamais été utilisé alors que l'information n'existait que
chez l'utilisateur.
**Détecté par** : l'utilisateur, à la deuxième tentative.

---
**18h27 — premier déploiement (`c752b1c`).** Le site part en ligne avec, sans
que personne ne le sache encore : un conteneur à 1040px, un rythme vertical
`clamp(72px, 11vw, 148px)`, un dégradé de titre à 120°/55%, et une section
« Réalisations » qui n'a pas encore montré son défaut.

---

### 4. La section « Réalisations » a été construite en entier puis entièrement supprimée
**Quand** : construite avant 18h27 (captures réelles via Edge headless,
mockup CSS pour Look & Find), retirée à 19h04, sur une capture d'écran de
l'utilisateur suivie d'un « retire ça » ambigu — clarifié par une question
avant d'agir.
**Temps perdu** : la section n'a vécu en ligne que 37 minutes, mais sa
construction (serveur Next.js local, capture headless, recadrage, CSS de
cadre téléphone, mockup CSS du viseur Look & Find) avait occupé une part
importante des ~69 minutes de travail initial — entièrement jetée.
**Pourquoi** : la demande initiale (« remplacer les blocs texte par de vraies
captures ou des mockups ») a été interprétée et exécutée en entier — y
compris un mockup CSS assez élaboré pour une appli sans build disponible —
sans vérifier d'abord, sur une version légère ou une description précise du
traitement visuel envisagé, que c'était bien la direction voulue. La première
occasion de le savoir a été la revue du résultat fini, pas avant.
**Détecté par** : l'utilisateur, sur le site déployé.

### 5. Le conteneur était trop étroit — et le premier correctif ne suffisait pas
**Quand** : introduit à 18h27 (1040px), signalé à 19h12 sur une capture
d'écran d'un grand écran (« occupe plus la largeur, c'est trop centré »),
corrigé à 19h14 (`d642f53`, →1360px). Signalé de nouveau à 20h27 (« bandes
noires latérales ~5cm de chaque côté »), corrigé à 20h30 (`e7f53da`,
→1600px).
**Temps perdu** : 47 minutes jusqu'au premier correctif, puis 1h16
supplémentaires jusqu'au bon réglage — 2h03 au total depuis la mise en ligne,
en deux allers-retours au lieu d'un.
**Pourquoi** : le max-width (1040px, hérité du site précédent) n'a jamais été
remis en question à la conception, et le premier correctif a été sous-dimensionné — une estimation (1360px) plutôt qu'une vérification à la largeur
réelle du poste de l'utilisateur, visiblement supérieure à 1920px d'après ses
propres captures d'écran. Mes propres vérifications desktop tournaient à
1440px dans le panneau de prévisualisation — jamais à la taille qui comptait
vraiment.
**Détecté par** : l'utilisateur, deux fois.

### 6. La grille de projets est passée à 3 colonnes sans qu'on le demande
**Quand** : conséquence directe du premier élargissement du conteneur
(19h14), détectée et corrigée dans le même geste, avant tout commit séparé.
**Temps perdu** : nul.
**Pourquoi** : la grille utilisait `repeat(auto-fit, minmax(340px, 1fr))` —
un nombre de colonnes qui se recalcule silencieusement dès que la largeur
disponible change, y compris pour une raison sans rapport (ici, l'élargissement
du conteneur). Le nombre de colonnes n'était piloté nulle part explicitement,
alors que la mise en page (calquée sur un PDF de référence) exigeait
exactement deux colonnes.
**Détecté par** : moi, vérification desktop dans le même tour de travail.

### 7. Le rythme vertical entre les sections créait des vides énormes
**Quand** : introduit à 18h27 (`clamp(72px, 11vw, 148px)`, plus deux valeurs
`vh` propres au héros et à la CTA qui s'additionnaient à ce même espacement),
signalé en détail à 19h52, corrigé à 19h55 (`d331c56`).
**Temps perdu** : 1h28 depuis la mise en ligne. Le défaut était visible dans
au moins deux captures d'écran regardées entre-temps (19h12 pour le
conteneur, une autre pour « retire ça ») sans être repéré ni par moi ni
signalé alors.
**Pourquoi** : le rapport reçu à 19h52 citait des numéros de ligne et des
valeurs CSS exactes — un niveau de précision qui indique un diagnostic fait
ailleurs (lecture directe du code ou d'un autre outil), pas une remontée
visuelle spontanée. Je n'ai fait qu'appliquer un correctif déjà préparé,
alors que le calcul (`11vw` plafonné à 148px, déjà proche de son maximum dès
1440px de large — largeur à laquelle je testais moi-même) était vérifiable
sans outil externe.
**Détecté par** : l'utilisateur ou un outil tiers qu'il a consulté — pas moi.

### 8. Le dégradé turquoise→violet du titre restait trop discret
**Quand** : introduit à 18h27 (`120deg`, violet seulement sur les 45 derniers
%), signalé à 20h27, corrigé à 20h30 (`e7f53da`).
**Temps perdu** : 2h03 depuis la mise en ligne.
**Pourquoi** : ce n'était pas un bug mais un arbitrage — respecter « turquoise
dominant » tout en gardant un contraste de texte suffisant a mené à repousser
le violet loin dans le dégradé. Cet arbitrage n'a jamais été présenté comme
tel à la livraison (« j'ai mis le violet en touche finale pour rester
dominant-turquoise, dis-moi si tu veux plus de violet visible ») — resté
implicite dans le commentaire du code, invisible pour quiconque ne lit pas le
CSS.
**Détecté par** : l'utilisateur (ou le même outil tiers que le point 7, dans
le même message).

## Déviation par rapport à la priorité annoncée

La consigne d'origine demandait de « vérifier prioritairement le rendu [...]
sur mobile avant le desktop ». Dans les faits, l'ordre a été respecté à
chaque changement (320/375/390px systématiquement avant le desktop). Ce n'est
donc pas l'ordre qui a dévié, mais la rigueur : le mobile était vérifié à des
largeurs réelles et variées, le desktop toujours à une seule largeur de
confort (1440px, parfois moins dans les captures réduites du panneau de
prévisualisation) — jamais à l'échelle où les problèmes 5, 6, 7 et 8 sont
devenus visibles. « Mobile d'abord » a fini par vouloir dire, en pratique,
« desktop testé mais pas vraiment ».

## Ce qui, dans le processus, a permis que ça traîne

- **Une seule largeur desktop de test**, jamais mise à jour vers ce que les
  captures d'écran de l'utilisateur montraient pourtant clairement (un
  moniteur large, 1920px ou plus).
- **Des revues ciblées sur un seul point signalé**, sans repasser sur le
  reste de la même capture d'écran — le rythme vertical (problème 7) était
  visible sur des captures déjà regardées pour autre chose.
- **Des arbitrages de design faits en silence** (problème 8), donc
  invisibles tant que personne ne relit le CSS ou ne le remarque à l'œil des
  semaines plus tard.
- **Un gros morceau construit avant confirmation** (problème 4) sur une
  consigne formulée en termes généraux, sans étape intermédiaire légère.
- **Des noms déduits de sources indirectes** (problème 3) plutôt que
  demandés directement, alors qu'une seule question aurait réglé le point
  du premier coup.

## Règles proposées pour CLAUDE.md

Prêtes à coller, sur le modèle des règles déjà présentes.

---

**Tester le desktop à la largeur réelle du poste, pas à une largeur de
confort.**

Une vérification « desktop » à 1440px dans un panneau de prévisualisation ne
dit rien de ce qu'un moniteur de 1920px et plus donne à voir — conteneurs
trop étroits, espacements en `vw`/`vh` qui n'atteignent leur plafond qu'à
cette échelle, dégradés qui semblent équilibrés à une taille et déséquilibrés
à une autre restent invisibles en dessous de ce seuil.

**Pourquoi** : sur la refonte de `lefouzebreizh.github.io` (09/09/2026), trois
défauts distincts (conteneur trop étroit, rythme vertical démesuré, dégradé
de titre trop discret) sont restés en ligne de 47 minutes à plus de 2 heures
chacun, invisibles à 1440px, immédiatement visibles sur les captures d'écran
réelles de l'utilisateur à plus grande largeur.

**Comment appliquer** : pour toute vérification desktop d'un site ou d'une
page, tester au minimum à 1920px de large en plus de la largeur de confort
habituelle — surtout quand une valeur `clamp()` ou `minmax()` contient un
terme en `vw`/`vh`, dont l'effet croît justement avec la largeur d'écran.

---

**Revérifier toute la capture d'écran, pas seulement le point signalé.**

Quand un retour porte sur un défaut précis visible sur une capture d'écran,
regarder aussi le reste de ce qui y est visible avant de répondre — pas
seulement corriger le point nommé.

**Pourquoi** : le rythme vertical démesuré du site Lefouzebreizh était visible
sur au moins deux captures d'écran regardées pour d'autres raisons (le
conteneur trop étroit, une demande de suppression de section) sans être
repéré ni signalé à ces occasions — il a fallu un rapport séparé, plus tard,
pour le voir traité.

**Comment appliquer** : face à une capture d'écran envoyée pour un point
précis, faire un balayage rapide du reste de ce qu'elle montre avant de
répondre uniquement sur le point signalé.

---

**Dire tout arbitrage de design fait à la livraison, pas seulement le coder.**

Quand une exigence en contredit une autre (ici : « turquoise dominant » vs.
« violet bien visible ») et qu'un dosage a été choisi pour concilier les
deux, le dire explicitement au moment de la livraison plutôt que de le
laisser vivre seulement en commentaire dans le code.

**Pourquoi** : le dégradé du titre du site Lefouzebreizh a été délibérément
réglé pour garder le violet discret (contrainte de contraste + turquoise
dominant), sans jamais présenter ce compromis à l'utilisateur — qui ne l'a
découvert et fait corriger que 2h03 plus tard, à l'usage.

**Comment appliquer** : à chaque livraison visuelle, lister en une phrase les
arbitrages qui ne sont pas la demande initiale au mot près, avec la
possibilité explicite de les inverser sur demande.

---

**Ne jamais déduire le nom exact d'un produit — le demander.**

Un nom de dossier, une étiquette d'interface ou la prose d'un document tiers
ne donnent pas fiablement le nom officiel complet d'un produit ou d'une
appli. Poser la question une fois plutôt que d'écrire un nom déduit qui devra
être corrigé.

**Pourquoi** : le coffre-fort numérique du studio Lefouzebreizh a été nommé
« Le Coffre » (déduit d'un nom de dossier), puis « Le Tiroir Secret » (déduit
d'une étiquette d'interface et d'un PDF), avant que son vrai nom — « Mon
Tiroir Secret » — soit connu, sur correction directe.

**Comment appliquer** : dès qu'un nom de produit, d'appli ou de marque doit
apparaître dans un livrable et n'est pas explicitement donné dans la
consigne, le demander avant de l'écrire — pas après l'avoir déduit et publié.

---

**Confirmer le traitement visuel avant de construire un gros morceau sur une
consigne générale.**

Une demande formulée en termes généraux (« remplace X par de vraies
captures ou des mockups ») laisse une marge d'exécution large. Avant d'y
investir un travail de construction substantiel (récupération d'assets
réels, mise en place d'un serveur local, mockup CSS élaboré, nouvelle mise en
page), décrire précisément le traitement envisagé ou en montrer une version
légère, et attendre un accord.

**Pourquoi** : la section « Réalisations » du site Lefouzebreizh a demandé un
travail de construction conséquent (captures réelles via navigateur headless,
serveur Next.js local, mockup CSS pour une appli sans build disponible) pour
finir entièrement supprimée moins d'une heure après sa mise en ligne, sur la
première vraie occasion qu'a eue l'utilisateur de réagir au résultat fini.

**Comment appliquer** : pour toute exigence formulée sans détail d'exécution
et dont la construction dépasse quelques minutes, décrire le traitement visé
en une ou deux phrases avant de le construire en entier.

---

**Piloter un nombre de colonnes exact par un point de rupture explicite, pas
par `auto-fit`/`minmax`.**

Quand une mise en page doit garder un nombre de colonnes précis (calqué sur
une référence, par exemple), fixer ce nombre par `@media (min-width: Xpx) {
grid-template-columns: repeat(N, 1fr); }` plutôt que par
`repeat(auto-fit, minmax(...))`, qui recalcule silencieusement le nombre de
colonnes dès que la largeur disponible change — y compris pour une raison
sans rapport avec cette grille.

**Pourquoi** : la grille de projets du site Lefouzebreizh, calquée sur un PDF
à deux colonnes strictes, est passée à trois colonnes sans qu'on le demande,
simplement parce que le conteneur parent avait été élargi ailleurs dans le
même fichier.

**Comment appliquer** : dès qu'une maquette ou une référence impose un nombre
de colonnes fixe (pas simplement « autant que possible »), l'écrire en dur
par breakpoint plutôt que de le confier à `auto-fit`/`minmax`.

---

**Mesurer le texte réel dans une police d'affichage avant de figer sa
taille.**

Une police au caractère affirmé (grasse, géométrique, condensée ou non) ne
partage pas la largeur moyenne par caractère d'une police système. Avant de
figer une taille de police fluide (`clamp()`) sur un titre contenant un mot
précis (nom de marque, titre de page), vérifier ce mot-là, pas un texte
générique, à la largeur d'écran la plus étroite visée.

**Pourquoi** : le titre « Lefouzebreizh Studio » débordait et se faisait
couper à l'écran sur mobile dès le passage à une police plus large
(Unbounded), la taille ayant été réglée par analogie avec l'ancienne police
plutôt que mesurée sur ce mot précis.

**Comment appliquer** : après tout changement de police d'affichage, tester
le rendu du texte réel (pas un texte de remplissage) à la largeur d'écran
minimale visée, avant de considérer le réglage terminé.

---

**Vérifier le ratio d'une image avant de la placer dans un cadre à ratio
fixe.**

Avant d'utiliser `object-fit: cover` dans un cadre au ratio imposé
(esthétique « écran de téléphone », par exemple), comparer ce ratio à celui
des images réelles qui vont s'y trouver. Si le cadre est proportionnellement
plus haut que l'image, le rognage se fait sur les côtés — dangereux pour tout
texte collé au bord de l'image source.

**Pourquoi** : deux captures d'écran de démonstration ont été rognées
horizontalement au point de perdre des mots (« LE TIROIR SECRET » devenu « E
TIROIR SECRET »), le cadre téléphone (ratio 9/17) étant proportionnellement
plus étroit que les captures réelles (ratios 0,48 et 0,62).

**Comment appliquer** : avant de fixer un `aspect-ratio` de cadre destiné à
recevoir des images variées, vérifier que ce ratio est au moins aussi large,
en proportion, que la plus large des images prévues — sinon le rognage
mangera leurs bords latéraux, pas seulement le haut ou le bas.

---

*Neuf problèmes, dont trois avec la même cause profonde (largeur d'écran de
test non représentative) et deux corrections nécessitant deux allers-retours
au lieu d'un. Rédigé le 2026-09-10 à la demande d'Erwann, à partir de
l'historique git et de la conversation.*
