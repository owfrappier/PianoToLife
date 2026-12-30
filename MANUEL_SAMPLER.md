# Sampler de PianoToLife — Manuel d'utilisation

*Version 11.9.7 · [English version](SAMPLER_MANUAL.md) · Manuel général : [Manuel d'utilisation](MANUEL.md)*

Le sampler intégré de PianoToLife joue **vos propres échantillons de piano**, avec tous les moteurs de PianoToLife
par-dessus. Ce manuel explique comment transformer un dossier d'échantillons en piano jouable, ce que fait chaque
bouton, et comment en tirer le meilleur.

---

## Sommaire

1. [Le principe : des notes pédale levée, tout le reste modélisé](#1-le-principe--des-notes-pédale-levée-tout-le-reste-modélisé)
2. [Démarrage rapide : un piano en 10 étapes](#2-démarrage-rapide--un-piano-en-10-étapes)
3. [Préparer vos échantillons](#3-préparer-vos-échantillons)
4. [La fenêtre EDIT](#4-la-fenêtre-edit)
5. [Les outils de mapping, dans l'ordre conseillé](#5-les-outils-de-mapping-dans-lordre-conseillé)
6. [Les réglages de chaque touche](#6-les-réglages-de-chaque-touche)
7. [Enregistrer et gérer les sets](#7-enregistrer-et-gérer-les-sets)
8. [La fenêtre MIX : micros et streaming](#8-la-fenêtre-mix--micros-et-streaming)
9. [Jouer le sampler](#9-jouer-le-sampler)
10. [Fichiers et dossiers](#10-fichiers-et-dossiers)
11. [Dépannage](#11-dépannage)
12. [Diffuser des pianos échantillonnés](#12-diffuser-des-pianos-échantillonnés)

---

## 1. Le principe : des notes pédale levée, tout le reste modélisé

Un piano échantillonné demande en général des milliers de fichiers : notes pédale enfoncée, échantillons de
relâchement, résonance, bruits de pédale… PianoToLife n'a besoin que **des notes pédale levée**. Tout ce qui se
passe autour de la frappe est **modélisé en direct** :

- la résonance sympathique des cordes libres ;
- la pédale de sustain, la demi-pédale et le bruit de pédale ;
- l'una corda (pédale douce) ;
- le relâchement, les étouffoirs et la vélocité de relâchement ;
- les notes répétées (une nouvelle frappe ne coupe pas la précédente).

Une banque de **3 à 6 couches de vélocité** suffit : PianoToLife lisse les marches entre les couches pour qu'elle
joue comme un piano très échantillonné. Les banques profondes (60 couches, plusieurs micros, des dizaines de
gigaoctets) sont lues depuis le disque en streaming et jouent tout aussi bien.

---

## 2. Démarrage rapide : un piano en 10 étapes

1. En haut de la fenêtre principale, passez **HOST / SAMPLER** sur **SAMPLER**, puis ouvrez **EDIT**.
2. Cliquez sur **NEW** pour un set vide.
3. Choisissez le micro (**MIC 1** pour une banque à un seul micro).
4. **Déposez vos échantillons** n'importe où sur la fenêtre : fichiers WAV, AIFF, FLAC ou `.ncw` de Kontakt, un
   dossier entier (sous-dossiers compris ; les releases, bruits, notes pédale enfoncée et una corda sont écartés
   d'après leur nom), un `.sfz` ou un `.dspreset` de Decent Sampler - ou cliquez **IMPORT...** (11.5.0, rangée du haut) et choisissez le dossier. PianoToLife écoute chaque échantillon, trouve sa touche et place les
   couches de vélocité. Une barre de progression suit l'import ; cliquez sur la ligne d'état pour l'arrêter.
5. Pour les autres positions de micro, choisissez **MIC 2**, **MIC 3**… et déposez leurs échantillons de la même
   façon.
6. Cliquez sur **AUTO DYN1** (une banque enregistrée de façon régulière d'une touche à l'autre) ou **AUTO DYN2** (une
   banque irrégulière) : PianoToLife écoute le A4, place ses couches sur l'intensité d'un vrai piano à queue, puis cale
   toutes les touches (10.6.2).
7. Cliquez sur **FIX STEPS** : les frontières orange et rouges entre couches deviennent vertes.
8. Cliquez sur **ALIGN ATTACKS** : chaque frappe démarre au même instant, quels que soient la couche et le micro.
9. Cliquez sur **BALANCE ▸ Smooth** : le volume est régulier d'une touche à l'autre.
10. Cliquez sur **SAVE SAMPLES...** (activez d'abord **FLAC** si vous voulez un fichier plus petit, sans aucune
    perte) : les échantillons vont dans leur `.wptl`. Puis, dans la fenêtre principale, réglez ses micros dans **MIX**
    et cliquez sur **SAVE AS** : l'instrument (`.ptlset`) est enregistré à côté de ses échantillons, avec le mapping et
    tous les réglages. Votre piano est prêt - deux fichiers, comme un `.nki` Kontakt et son `.nkx` (10.6.0).

Chaque outil a son **UNDO** (Cmd / Ctrl + Z) et son **REDO** (Maj + Cmd / Ctrl + Z) ; depuis la 10.6.2, les boutons
UNDO et REDO sont dans le panneau de droite, juste au-dessus des réglages de la touche. Depuis la 10.9.3, chaque étape
porte un nom : l'infobulle dit ce qu'UNDO / REDO va faire (par ex. *UNDO: AUTO DYN2*), la barre d'état ce qui a été
annulé, et un **clic droit** sur UNDO ou REDO liste les dernières étapes (jusqu'à 30) : choisissez-en une pour revenir
juste avant elle, d'un coup.

---

## 3. Préparer vos échantillons

**Quoi enregistrer ou rassembler**

- **Uniquement des notes pédale levée**, une frappe par fichier, assez longue pour entendre l'extinction.
- Autant de couches de vélocité par touche que vous voulez. Plus il y en a, mieux c'est, mais 3 couches jouent déjà
  bien.
- Autant de touches que vous voulez : une banque échantillonnée toutes les 2 ou 3 notes est complétée par
  **FILL GAPS**.
- Jusqu'à **5 positions de micro** (une par MIC).

**Formats** : WAV, AIFF, FLAC et `.ncw` de Kontakt (10.3.5), mono ou stéréo, toute résolution. Les échantillons
au-dessus de 48 kHz sont convertis en 44,1 / 48 kHz à l'enregistrement du set (un piano n'a rien d'utile au-dessus de
20 kHz) ; les `.ncw` sont toujours réécrits en WAV ou FLAC dans le set. Les banques chiffrées ne sont pas lues :
n'utilisez que des banques dont la licence le permet (depuis la 10.9.2, un popup le dit quand des `.ncw` chiffrés sont
déposés : ils gardent l'extension mais ne sont pas du NCW). Toutes les analyses (touche, niveau, brillance) se font **en
stéréo**, canal par canal : une touche en opposition de phase entre deux micros espacés est mesurée comme on l'entend.

**Nommer vos fichiers** : rien à renommer d'abord. Déposez le dossier tel quel : PianoToLife lit les noms qu'il comprend, et trouve
la touche et le niveau d'après le son. Ne renommez que si des échantillons ne sont pas à leur place ; voici les noms qu'il lit :

| Quoi | À écrire comme un mot séparé | Exemple |
|---|---|---|
| La touche | nom de note ou numéro MIDI (seul, ou collé après des lettres) | `Piano_C4_mf.wav`, `Piano_F#7_p.wav`, `Piano_060_mf.wav`, `Piano-NP60-103.wav` |
| La touche, numérotée de 1 à 88 (11.9.5) | le même numéro dans tous les noms, 1 = A0 .. 88 = C8 ; les prises d'une touche entre parenthèses | `48.wav`, `48(2).wav`, `48(3).wav` |
| La couche : nuance | `ppp pp p mp mf f ff fff` | `Steinway_C4_mp.wav` |
| La couche : plage de vélocité | `1-12`, `033-064` | `Steinway_C4_033-064.wav` |
| La couche : vélocité | `v64`, `vel64` | `Steinway_C4_v64.wav` |
| La couche : numéro | `layer3`, `L3`, `VL3`, `dyn3` | `Steinway_C4_L3.wav` |
| La couche : vélocité juste après la touche (10.3.8) | un nombre après la note | `Piano-A2-40.wav`, `Piano-NP60-103.wav` |
| La couche : n'importe quel nombre qui suit l'intensité (10.3.8) | trouvé en comparant les nombres avec les niveaux mesurés des couches (un numéro de prise ou un temps de marteau, dans un sens ou dans l'autre) | `Piano_B3_M1_138_126.wav` |

**Touches numérotées de 1 à 88** (11.9.5) : reconnues quand on dépose tout le dossier (12 touches différentes au moins, du grave
à l'aigu), et gardées seulement si le son est d'accord ; sinon les nombres sont lus comme avant. Avec plusieurs prises par
touche, celles de même niveau sont des round robins (une seule est gardée), celles dont le niveau change par marches sont les
vélocités. La ligne d'état dit « keys numbered 1 to 88 in the names: 1 = A0 ».

Utilisez **un seul style pour toute la banque**. Un micro (`mic2`) n'est jamais lu comme une couche. Les **round
robins** (`rr2`, `seq2`, ou un dernier nombre juste après la touche quand le nom porte une couche :
`Piano_Dyn1_21_02`) sont écartés après le premier : REP donne à chaque frappe sa propre variation. Les noms de notes en
minuscules fonctionnent aussi (`f#7`, `c8`) ; une touche écrite `109` est lue comme C8. Des noms décalés d'une ou deux
octaves pour toute la banque (A0 nommé `A-2` ou `A-1`) sont corrigés à l'import. Avec AUTO LAYERS désactivé, les
vélocités écrites dans les noms deviennent les plages des couches : de chaque nombre jusqu'au suivant, ou — quand les
nombres finissent à 127 et qu'aucun ne vaut 1 — jusqu'à chaque nombre (la vélocité à laquelle la couche a été
enregistrée).

**Les banques imparfaites ne posent pas de problème.** PianoToLife gère les banques normalisées (chaque couche
remontée au même pic), mal coupées (frappes jusqu'à 1,5 s en retard, débuts coupés dans le son), nommées avec une ou
deux octaves de décalage, ou dont les micros ont été coupés séparément. Les notes aiguës très douces, où le bruit du
marteau dure plus que la corde, sont vérifiées sur leurs 150 premières ms (10.3.8).

---

## 4. La fenêtre EDIT

### La carte

La grande grille montre les **88 touches** (horizontalement) et les **vélocités 1 à 127** (verticalement). Chaque
rectangle est une **zone** : un échantillon, sur une touche, pour une plage de vélocités. La grille montre le micro
choisi avec **MIC 1 à 5**.

La ligne entre deux couches d'une touche est colorée selon la **marche de timbre** entendue quand on joue de part et
d'autre : **vert** sous 2 dB, **orange** sous 5 dB, **rouge** au-dessus.

**Souris et clavier**

| Action | Comment |
|---|---|
| Sélectionner des zones | Glisser n'importe où pour tracer un rectangle (comme Kontakt) ; un clic sélectionne une zone ; Maj ajoute ou retire |
| Déplacer des zones | Glisser une zone sélectionnée (blanche) |
| Changer les vélocités | Glisser le bord haut ou bas d'une zone sélectionnée ; ou flèches Haut / Bas (bord haut), Alt / Option + flèches (bord bas), Maj = 10 à la fois |
| Étirer un échantillon sur les touches voisines | Cmd / Ctrl + glisser sur le côté (Cmd / Ctrl + clic : sans étirement) |
| Supprimer | Suppr / Retour arrière : les zones sélectionnées ; sans sélection : toutes les couches de la touche choisie (ce MIC) |
| Afficher en jouant | **SHOW BY MIDI** activé (10.4.3) : la touche jouée s'affiche dans le panneau de droite, avec une ligne rouge dans la zone qui a sonné à cette vélocité, et la vélocité jouée à côté du nombre de couches (10.4.6). La sélection ne change pas. |
| Écouter un échantillon | Clic droit dessus dans le panneau latéral ou dans la grille (▶ vert) ; nouveau clic droit = arrêt |

Le **panneau latéral** montre dans son titre la touche, le micro et le nombre de couches qui y sont placées (10.4.2), puis les zones de la touche choisie : plage de vélocités, gain, fichier, touche entendue et
son accord en cents, sa brillance, la vélocité dont elle a le timbre, la marche avec la couche du dessous, et où se
trouve sa frappe. Une zone **orange** signale que la touche entendue diffère du nom de fichier : vérifiez-la. Dans le
panneau latéral (10.3.8), un **clic** sur un échantillon le sélectionne (surligné), la souris **dessus** affiche ses
informations (fichier, format audio, touche, vélocités, gain, niveau, brillance, accord, frappe) et un **clic droit**
le fait entendre seul. Une longue liste défile avec la molette ou les lignes ▲ / ▼, et suit la sélection.

**Ce qu'on entend en EDIT** (10.3.8) : le micro affiché (MIC 1 à 5) seul et neutre — 0 dB, centré, pleine largeur,
sans délai, sans L↔R, BODY à 0 — quel que soit le MIX. De retour dans la fenêtre principale, le MIX reprend la gestion
des micros. **MIX** (11.4.0, à droite de MIC 5) : tous les micros entendus ensemble, comme dans la fenêtre principale
(chacun à son niveau du MIX, avec les réglages), pendant que vous continuez à éditer celui affiché. Éteint par défaut.

### Les options du haut

| Option | Ce qu'elle fait | Par défaut |
|---|---|---|
| **Référence** (Grand D / Grand B / Upright) | Le piano dont les courbes d'intensité et de brillance servent à placer les couches et leurs gains | Grand B |
| **AUTO KEY** | Chaque échantillon va sur la touche de son son (vérifiée avec le nom de fichier). Désactivé : touche du nom de fichier, sinon là où on le dépose ; 12 échantillons ou plus dont les noms ne donnent aucune touche sont quand même placés d'après leur son (11.9.5) | Activé |
| **AUTO LAYERS** | Plages de vélocité et gains placés sur la référence. Désactivé : les couches d'une touche se partagent les vélocités à parts égales (ou prennent les plages écrites dans les noms) | Activé |
| **Samples** (auto / Normalised / Not normalised, 10.3.8 ; à côté d'AUTO LAYERS depuis la 10.4.6) | Comment AUTO LAYERS et AUTO DYN rangent et placent les couches d'une touche. **Not normalised** (la banque garde sa dynamique) : selon leurs niveaux, sur la courbe d'intensité de la référence. **Normalised** (chaque couche remontée au même niveau) : selon leur brillance. **Auto** : selon les niveaux quand les couches de la touche ont plus de 12 dB d'écart. En auto, AUTO DYN traite aussi le A4 comme normalisé quand ses couches culminent au même niveau. Un changement replace toutes les touches (les touches réglées à la main sont gardées). **Depuis la 10.9.1, AUTO DYN vous dit lequel convient** (voir AUTO DYN1 / AUTO DYN2) | Auto |
| **AUTO NAME** | Les nuances, vélocités ou numéros de couche des noms de fichier fixent l'ordre des couches (plus sûr quand deux couches se ressemblent). Depuis la 11.3.4 aussi une nuance collée à un numéro de couche (*1pp*, *2mp*, *pp1*) | Activé |
| **SOFT TIMBRE** + COLOR | Une note jouée sous la vélocité de sa couche prend le timbre plus sombre d'une frappe plus douce (la couleur 2–4 kHz et 4–8 kHz du piano de référence, mesurée sur chaque touche et chaque vélocité), pas seulement un niveau plus bas : des pp sous la couche la plus douce et des frontières lisses. COLOR (−100 à +100 %) dose l'effet | Activé, 0 % |
| **HARD TIMBRE** + COLOR | Une note jouée au-dessus de la vélocité de sa couche devient plus brillante, comme une frappe plus dure sur le piano de référence (mesuré sur chaque touche, jusqu'à +18 dB) : avec peu de couches, les vélocités intermédiaires sonnent comme de vraies frappes. Pour une couche du haut qui n'est pas vraiment fff, ou un set avec peu de couches | Désactivé, 0 % |
| **MEDIUM TIMBRE** + COLOR (10.6.3) | La couleur des vélocités du milieu (environ v48–84, mp à mf), entre SOFT et HARD, comme le voicing du piano de référence (mesuré). Plus haut = plus brillant, plus bas = plus sombre ; 0 % = tel que mesuré. Le niveau ne change pas | Activé, 0 % |
| **HAMMER** (10.6.3) | La dureté des marteaux, pour tout le piano et toutes les vélocités, comme la dureté des marteaux du piano de référence (mesurée). Plus bas : un piano que vous trouvez trop brillant devient plus doux, comme si un technicien avait piqué ses marteaux — autour de −20 %, un caractère plus romantique, des forte plus chauds ; vers −100 %, un son très feutré, proche d'une una corda. Plus haut : des marteaux durcis, les nuances douces deviennent plus brillantes. Le timbre seulement, le niveau ne change pas. Réglé à la main (AUTO COLOR n'y touche pas) | 0 % |
| **XCOLOR** (10.6.3) — Real layers transition enhancer | À chaque frontière entre deux couches, les deux jouent sur ce nombre de vélocités, celle du dessous s'effaçant pendant que celle du dessus arrive : on passe d'une vraie frappe à l'autre progressivement. Jamais plus de deux couches à la fois : la largeur est limitée par les couches de part et d'autre, donc un piano à beaucoup de couches (50 ou plus) n'en reçoit presque rien, ce qui est normal. Surtout utile jusqu'à une dizaine de couches ; adoucit aussi une couche un peu différente de ses voisines (sans la remplacer). **16 est un bon point de départ**, **avec ALIGN ATTACKS** : XCOLOR fait jouer deux couches ensemble, elles doivent être en phase, sinon elles se creusent l'une l'autre (un son de flanger). **11.9.3** : si ce n'est pas encore fait, PianoToLife propose de lancer ALIGN ATTACKS quand vous montez XCOLOR (LATER : XCOLOR joue quand même, et le bouton ALIGN ATTACKS reste orange) | Désactivé |
| **FADE IN** | Chaque échantillon commence par un fondu de 1 ms : un début coupé dans le son ne claque jamais | Désactivé |
| **FLAC** | Au prochain SAVE SAMPLES, les échantillons sont stockés compressés sans aucune perte (identiques au bit près, souvent 3 à 6 fois plus petits). Désactivé = WAV tels quels | Désactivé |

**SOFT TIMBRE / HARD TIMBRE et leur COLOR**

| Réglage | SOFT TIMBRE | HARD TIMBRE |
|---|---|---|
| Case décochée | Aucun effet, quel que soit COLOR | Aucun effet, quel que soit COLOR |
| COLOR **0 %** | **Actif, tel que mesuré** : une note jouée sous la vélocité de sa couche prend le timbre plus sombre d'une frappe plus douce ; à cette vélocité ou au-dessus, rien ne change | **Actif, tel que mesuré** : au-dessus de la vélocité de la couche, l'éclaircissement du piano de référence à cette vélocité (environ deux fois plus en 4–8 kHz qu'en 2–4 kHz) |
| COLOR au-dessus de 0 | Plus feutré : chaque note sonne comme une frappe jusqu'à 24 vélocités plus douce, même à la vélocité de sa couche | Plus brillant : commence jusqu'à 24 vélocités plus bas |
| COLOR entre 0 et −100 % | Moins d'assombrissement | Moins d'éclaircissement |
| COLOR **−100 %** | **Aucun effet** (comme décoché) | **Aucun effet** (comme décoché) |

0 % ne veut donc pas dire « éteint » mais « tel que mesuré sur le piano de référence ». Pour couper un effet, décochez
sa case ou mettez son COLOR à −100 %. Avec SOFT TIMBRE activé, on n'entend plus les sauts entre les couches de
vélocité. **MEDIUM TIMBRE** (10.6.3) fonctionne de la même façon pour les vélocités du milieu (environ v48–84). Depuis
la 10.6.3, SOFT, MEDIUM et HARD TIMBRE, HAMMER et XCOLOR ont leur propre rangée dans SAMPLER EDIT (la troisième).

**LISTEN** (10.6.3, panneau de droite, à gauche d'UNDO) : joue la touche affichée de la vélocité 1 à 127, une vélocité
sur 1, 2, 4 ou 8 (menu à côté), telle que vous l'entendrez — ses couches, leurs frontières et les couleurs. Recliquez
pour arrêter. Rien n'est mesuré ni modifié. Idéal pour écouter les passages entre couches après AUTO DYN, AUTO COLOR
ou XCOLOR.

**LISTEN sur une plage** (11.3.1) : clic droit sur LISTEN pour une bulle avec un curseur à deux poignées (*LISTEN from
v.. to v..*) et trois choix : **ALL 1-127**, **THIS LAYER** (les vélocités de la couche sélectionnée) et **ITS
BOUNDARY** (12 vélocités sous et au-dessus du haut de la couche sélectionnée, ou de son bas pour la couche la plus
forte : la transition entendue). LISTEN affiche alors la plage (par ex. *LISTEN 40-90*) et la joue avec le pas choisi à
côté ; la dernière vélocité de la plage est toujours jouée.

---

## 5. Les outils de mapping, dans l'ordre conseillé

Les outils sont dans la barre du bas, **dans l'ordre où les utiliser**, avec un **>** entre eux (10.5.6) :
**FILL GAPS > ALIGN ATTACKS > AUTO DYN1 ou AUTO DYN2 > FIX STEPS > AUTO COLOR > BALANCE > AUTO RELEASE**. Avec des
zones sélectionnées, la plupart agissent **sur leurs touches seulement** ; sans sélection, **sur toutes les touches**
du micro affiché. AUTO DYN1 et AUTO DYN2 agissent toujours sur toutes les touches. **SHOW BY MIDI** ne sélectionne rien : cliquez dans une
partie vide de la grille pour vider la sélection avant de travailler sur toutes les touches.

1. **FILL GAPS** — chaque touche sans échantillon est jouée par la touche échantillonnée la plus proche, transposée
   (la moitié de l'écart de chaque côté). Les échantillons propres d'une touche gagnent toujours.
2. **ALIGN ATTACKS** — trouve la frappe dans chaque échantillon et fait démarrer chaque couche et chaque micro 3 ms
   avant : plus de flottement quand la nuance change, des micros en phase. Les fichiers ne sont pas modifiés. Avant
   AUTO DYN, pour qu'il écoute des frappes bien alignées.
   **11.9.3 — les couches d'une même touche en phase** : ALIGN ATTACKS met maintenant toujours chaque couche en phase avec celle
   du dessous (avant, seulement si XCOLOR était actif), et la trouve bien plus souvent. Deux couches trop différentes pour être
   comparées (un autre enregistrement) restent calées sur leur frappe. Un piano déjà aligné ne change pas : pour en profiter,
   deux clics sur ALIGN ATTACKS (les attaques d'origine, puis le nouvel alignement).
   **11.4.1 — plusieurs micros : la question est posée.** **EACH ON ITS OWN** (par défaut, comme avant) : chaque micro
   sur sa propre frappe. **TOGETHER** : la frappe mesurée sur un seul micro - choisissez-le dans la liste, **le plus
   proche du piano est conseillé** (sa frappe est la plus nette) - et tous les micros de la couche déplacés d'autant :
   le décalage entre les micros reste exactement celui de la librairie. TOGETHER quand la librairie joue en place en
   HOST mais que des notes se décalent ici entre micros (sur les micros d'ambiance, la frappe douce peut être trouvée à
   quelques ms près). Certaines librairies ne sont pas alignées dans leurs samples (leur propre lecteur corrige) : réglez
   alors le délai de chaque micro dans MIX. Une fois fait, **ALIGN ATTACKS est allumé** (11.4.2) : allumé = attaques alignées ; un
   clic remet alors les attaques d'origine des samples sur tous les micros (une étape d'UNDO), à tout moment, même après
   SAVE ; éteint = les attaques d'origine. Si les attaques d'origine jouent mal, ce sont les samples eux-mêmes qui sont
   mal découpés à leur début - pas PianoToLife. Sous KEY -
   MIC - LAYERS, une petite ligne indique : *Attacks: original / aligned - EACH ON ITS OWN / aligned - TOGETHER
   (measured on MIC n) / partly aligned*. **DRY ne change jamais le décalage entre les micros.**
   **11.4.2 — samples en opposition de phase** : un sample stéréo dont la gauche et la droite s'annulent une fois
   additionnées (« side only » : un micro câblé à l'envers, ou un enregistrement Mid / Side à décoder) n'était placé nulle
   part (PianoToLife entendait un silence). Il est maintenant analysé sur son canal gauche, et à la fin de l'import une
   fenêtre les liste : **KEEP THEM** (en stéréo ils jouent tels qu'enregistrés ; en mono et pour la résonance ils sont
   presque muets) ou **LEAVE THEM OUT** (une étape d'UNDO). Mieux : corriger les fichiers de la librairie et les
   réimporter. **Resonance Level très bas** : une capture du modèle ou un AUTO CAL de la résonance avec Resonance Level
   à -20 dB ou moins est signalé d'abord, avec 0 dB proposé.
   **11.4.3 — SAME LAYERS** (deuxième ligne de SAMPLER EDIT, après DRY) : chaque autre micro reprend exactement les
   plages de vélocité (et les gains) du **micro de référence** choisi - le plus proche du piano -, sample par sample : à
   chaque vélocité tous les micros jouent **la même frappe** de l'enregistrement. AUTO LAYERS (et AUTO NAME quand les noms
   ne donnent pas l'ordre) placent chaque micro sur ses propres mesures : un micro d'ambiance entend un autre niveau et un
   autre timbre que le micro proche et pouvait jouer une autre frappe - jamais en phase, quoi que fasse ALIGN ATTACKS. Les
   samples sont associés par leur **nom de fichier** (ce qui est dans tous les noms d'un micro - son propre nom, ex.
   *Close* / *Room* - retiré), sinon par leur ordre sur la touche. Les samples sans correspondant sur le micro de
   référence (une frappe en trop, un sample d'une autre touche, un key-off oublié) sont listés à la fin : **REMOVE THEM**
   (une étape d'UNDO) ou **KEEP THEM**. Les touches traitées passent « à la main » (AUTO LAYERS ne les déplace plus).
   Ordre avec plusieurs micros : **AUTO NAME seul → SAME LAYERS → ALIGN ATTACKS TOGETHER** (sur le même micro de
   référence).
   **11.4.3 — KEY COLOR** (ligne du bas, entre FIX STEPS et AUTO COLOR) : égalise les marteaux d'une touche à l'autre.
   La brillance de chaque frappe est mesurée (énergie au-dessus de 2,5 kHz dans les 100 premières ms), chaque touche
   comparée à ses voisines (3 de chaque côté, A0..C6) à la même vélocité, sur chaque micro. Une touche qui sort du lot sur
   au moins 70 % de ses couches de 1,5 dB ou plus est égalisée par deux filtres en plateau (2 et 4 kHz, au plus 6 dB, sans
   CPU en plus) ; un sample isolé est laissé ; la pente naturelle (basses plus sombres, aigus plus brillants) reste. La
   **touche de référence** (C3..C5) garde sa couleur et tout le piano la suit - choisissez le marteau que vous préférez.
   **Force** 25-100 %. **Allumé = entendu** : un clic l'éteint en gardant ses valeurs (comparaison immédiate) ; éteint, un
   clic ouvre une fenêtre qui dit qu'il est déjà mesuré : **TURN IT ON**, **MEASURE AGAIN** (autre référence ou force) ou
   **TAKE IT OFF** (toutes les touches telles qu'enregistrées). Appliqué de la même façon à tous les micros d'une touche
   (la même frappe : les micros restent ensemble). Le panneau de droite affiche
   *key color +x dB* par sample. Ordre : ... FIX STEPS > KEY ATTACK > **KEY COLOR** > AUTO COLOR > AUTO GAIN.
   **11.4.3 — KEY ATTACK** (ligne du bas, avant KEY COLOR) : égalise les frappes d'une touche à l'autre. La saillie de
   chaque frappe - la crête de ses 5 premières ms contre le niveau des 45 ms suivantes - est mesurée sur chaque micro et
   comparée aux touches voisines (3 de chaque côté) à la même vélocité ; une touche qui sort du lot sur au moins 70 % de ses
   couches de 1,5 dB ou plus voit ses 5 premières ms après la frappe montées ou baissées (retour à la normale en 10 ms, au
   plus 6 dB, chaque micro à sa propre frappe : les micros restent ensemble). Touche de référence, force, allumé / éteint
   et la fenêtre comme KEY COLOR. Il égalise le poids de la frappe, pas le moment du marteau sur un piano mal réglé.
   Ordre : ... FIX STEPS > **KEY ATTACK** > **KEY COLOR** > AUTO COLOR > AUTO GAIN. SAMPLER EDIT fait 1440 de large (11.4.3).
   **11.4.3 — allumé = entendu** : ALIGN ATTACKS, KEY ATTACK, KEY COLOR, AUTO COLOR, AUTO GAIN et AUTO PAN sont allumés quand ce
   qu'ils ont fait est entendu ; un clic sur un bouton allumé l'éteint (ses valeurs gardées) pour comparer tout de suite.
   Éteint, un clic propose TURN IT ON ou de le refaire. AUTO GAIN est maintenant gardé à part du Gain de chaque touche (vos
   propres réglages de Gain restent ; un set équilibré avant la 11.4.3 garde son équilibre dans Gain jusqu'à un nouveau
   AUTO GAIN).
   **11.4.3 — ordre avec plusieurs micros** : AUTO NAME seul à l'import ; sur le micro de référence (le plus proche)
   AUTO DYN, FIX STEPS, KEY ATTACK, KEY COLOR, AUTO COLOR, AUTO GAIN (ex-BALANCE), AUTO PAN, AUTO RELEASE ; puis **SAME
   LAYERS** depuis ce micro - tous les micros reprennent ses couches (un set aligné TOGETHER est réaligné). FIX STEPS : un
   deuxième clic ne change plus rien une fois les frontières bonnes.
   **11.4.3 — la touche dans les noms de fichiers** : PianoToLife trouve, sur tout le dépôt, la partie des noms qui
   est la touche (au même endroit dans au moins 80 % d'entre eux) et lit celle-là : un code après elle
   (*Grand_C6_v127_B8OP* : pas *B8*) ne déplace plus un sample. Le mieux reste des noms avec seulement la touche et la
   couche (*Grand_C6_v127.aif*).
   **Changer de micro** dans SAMPLER EDIT ne recharge plus rien : tous les micros qui ont des samples restent en mémoire
   pendant l'édition (demandé d'abord si cela prendrait plus de la moitié de la mémoire de l'ordinateur).
3. **AUTO DYN1 / AUTO DYN2** (10.6.2 ; un seul AUTO DYN avant, appelé RECAL A4 avant la 10.4.2) — tous deux écoutent
   le A4 aux 127 vélocités, placent ses couches là où leur intensité les met sur la courbe de référence et les mettent
   à niveau. Ils mesurent aussi l'accord du A4 (envoyé à SR A4 Tuning : cette valeur joue le set tel qu'il a été
   enregistré ; RESET dans la fenêtre TEMPERAMENT y revient).
   Ensuite :
   - **Votre ordre est gardé** (11.3.4) : sur une touche dont toutes les couches ont été réglées à la main, sans
     chevauchement des vélocités, AUTO DYN1 et AUTO DYN2 gardent cet ordre (les valeurs trouvées le suivent).
   - **AUTO DYN1** (global, comme avant la 10.5.6) : chaque touche qui a **autant de couches que le A4** reçoit les
     plages de vélocité du A4 et est mise à niveau ; les touches qui ont un autre nombre de couches restent telles
     quelles (AUTO DYN2 les place). Pour une banque enregistrée de façon régulière d'une touche à l'autre.
   - **AUTO DYN2** (par touche, l'AUTO DYN de la 10.5.6) : **chaque autre touche est écoutée et placée pour
     elle-même**, quel que soit son nombre de couches, sur la même courbe de référence (la courbe de niveau
   de la référence est la même sur toutes les touches), puis **lissée avec ses voisines** (2 touches de chaque côté)
   pour que les frontières ne sautent pas d'une touche à l'autre, et mise à niveau. Les banques irrégulières (une
   couche jouée plus fort sur certaines touches, un échantillonnage à la main, une couche absente dans un registre)
   deviennent égales le long du clavier. Le A4 reste l'ancre ; les gains des touches (BALANCE) sont gardés.
   Fonctionne sur les banques normalisées (en crête ou en volume) : le A4 est alors placé d'après l'attaque et la
   brillance de ses couches, et les autres touches reprennent son placement par rang. Il suit le réglage **Samples**
   (10.4.6). Depuis la 10.5.1, il écoute avec SOFT / HARD COLOR tels qu'ils sont joués, et quand deux couches douces ou
   plus seraient entassées sous v16 (un pp enregistré plus doux que ce que joue la référence), elles sont réparties
   régulièrement de v1 jusqu'à la première couche au-dessus, leurs gains calés sur la courbe de référence (Dynamics ne
   change pas ; le souffle d'une couche très douce monte avec son gain).
   **RANGE** (10.9.0), dans la fenêtre AUTO DYN une fois l'analyse faite : la plage dynamique de tout le clavier,
   **−10 à +10 dB** — comme entre un piano finement régulé et un piano moins égal (la régulation de la mécanique et
   l'harmonisation des marteaux changent jusqu'où un piano joue doux et fort). **+** = plus large (v1 jusqu'à 10 dB plus
   doux), **−** = plus serré (les notes douces plus fortes). v127 ne bouge pas et les couches jouées restent les mêmes :
   seuls les niveaux changent, le long de la courbe de référence ; la courbe verte de la fenêtre suit. Rien n'est
   réécouté ; un seul UNDO ; double-clic = 0. **Un nouvel AUTO DYN remet RANGE à 0** : réglez-le après l'analyse, puis
   relancez AUTO COLOR.
   **Quel réglage Samples convient à votre banque** (10.9.1) : avant la fenêtre AUTO DYN, un message dit ce que montrent
   les samples bruts — si la couche la plus forte culmine au même niveau sur presque toutes les touches (une banque
   normalisée : un vrai enregistrement varie d'une touche à l'autre), l'écart entre les couches du A4 comparé à un vrai
   piano — et si le réglage Samples utilisé lui convient. Sinon, **un clic règle celui qui est conseillé et relance le
   même AUTO DYN** (ou gardez le résultat).
4. **FIX STEPS** — déplace les frontières orange et rouges vers la vélocité où les deux timbres se rejoignent,
   lissée sur les touches voisines. À lancer **après** AUTO DYN1 / DYN2 (ils replacent les frontières selon
   l'intensité).
5. **AUTO COLOR** (10.5.1) — règle SOFT, MEDIUM (10.6.3) et HARD COLOR pour que la brillance des couches suive la
   couleur du piano de référence, du piano au forte (mesurée sur A2, A3, A4, A5 à 13 vélocités, 2–4 et 4–8 kHz, comme
   sur la référence ; seule la forme compte, un piano peut rester plus clair ou plus sombre dans l'ensemble). Depuis la
   10.6.3, il demande d'abord quelles zones régler : **SOFT, MEDIUM et HARD, toutes cochées par défaut** (elles
   marchent mieux ensemble) ; décochez une zone pour la laisser telle quelle — elle est alors éteinte, et sa case TIMBRE
   de la rangée suit. HAMMER n'est jamais touché. À relancer après un AUTO DYN. UNDO remet les curseurs. Depuis la 10.9.0, il suit **RANGE** : une vélocité rendue
   plus douce vise une couleur plus sombre, une plus forte une couleur plus claire, comme sur un vrai piano.
   **Depuis la 11.4.0, deux limites** dans la même fenêtre (votre choix est retenu) :
   - **Never brighter than the reference** (cochée par défaut, pour les pianos déjà brillants) : une couche peut être
     rendue plus claire jusqu'à la référence, jamais au-delà.
   - **Never darker than the piano is** (décochée par défaut, pour les pianos déjà mats) : la couleur n'enlève jamais de
     brillance aux samples d'origine.
   La plupart des banques sont échantillonnées avec beaucoup de couches fortes et peu de douces ; sans la première
   limite, AUTO COLOR pouvait ajouter de la brillance à un forte déjà clair, et le piano devenait métallique. **Nous
   conseillons le réglage par défaut** (la première limite cochée, la seconde non) : tous les pianos essayés sonnent
   mieux et plus égaux avec lui.
6. **BALANCE** — égalise le volume d'une touche à l'autre, mesuré à la vélocité 127 (les couches de chaque touche
   suivent).
   - **Smooth** : la courbe propre du set, sans les sauts (l'équilibre grave-aigu de l'enregistrement est gardé).
   - **Grand D / Grand B / Upright** : l'équilibre grave-aigu d'un piano de référence, au niveau de votre set.

   Il règle le gain des touches (au plus ±6 dB) ; plages de vélocité, gains des couches et dynamique ne sont pas
   touchés.
7. **AUTO RELEASE** — le temps de relâchement de chaque touche, mesuré sur un piano de concert (380 à 510 ms jusqu'à
   −60 dB), Infinite au-dessus de **Undamped Keys Above**. Ce réglage est aussi dans le panneau de touche
   (**Undamped**, le même que celui de la fenêtre principale) ; bougé à la main, les touches qui le franchissent
   reçoivent de nouveau AUTO RELEASE (10.3.8). Depuis la 10.6.2, AUTO RELEASE affiche d'abord la dernière touche avec
   étouffoir et demande si c'est bien la dernière note étouffée de votre piano ; changez-la là si besoin (le même
   réglage partout), puis AUTO RELEASE se lance.
8. **LEVEL** et **AUTO** (à gauche des outils, près du curseur de niveau) — le niveau de tout le set ; AUTO fait
   culminer la note la plus forte à la vélocité 127 à −9 dBFS (de la marge pour les accords, la résonance et le
   relâchement). De préférence à la fin. C'est le vrai niveau de l'instrument : VOL (près du Ceiling) est un
   volume d'écoute (sauvegardé avec le preset depuis la 10.9.2) ; réglez donc le niveau ici, et tous vos instruments
   restent cohérents.

### Retirer la salle des échantillons : DRY / DENOISE (10.9.0)

Issu de nos recherches sur la modélisation d'enregistrements de vrais pianos. Un piano enregistré dans une salle qui
sonne trop — ou qui ne convient pas à votre musique — garde cette salle dans chaque échantillon. **DRY** la retire,
pour que vous placiez le piano dans la salle de votre choix avec la **REVERB** (ALGO ou IR, 10.9.2) : une seule salle propre pour tout ce
que PianoToLife joue et ajoute.

**Comment ça marche.** Pour chaque échantillon, PianoToLife trouve les harmoniques de la note sur l'échantillon
lui-même (dans le grave à partir de l'écart des harmoniques fortes, la fondamentale des notes les plus graves étant très
faible sur tous les pianos ; dans l'aigu avec une recherche élargie, l'accord étant étiré). Il garde le contenu réel de
chaque harmonique — battements des cordes du chœur compris — et retire ce qu'il y a entre elles : la salle, le souffle,
une partie du corps. **La frappe reste l'originale** : DRY attend que le choc, la caisse et les cordes voisines soient
retombés juste au-dessus de la salle (80 à 600 ms, mesuré sur chaque échantillon), puis arrive progressivement.
**100 % est sans risque**.

**DENOISE** est léger et prudent : le souffle est mesuré sur chaque échantillon et baissé de 12 dB au plus, lissé dans
le temps pour ne jamais « gazouiller ».

**NOISY LIBRARY** (11.3.4, à droite de DENOISE) : pour les banques enregistrées avec beaucoup de souffle. DRY raccourcit
la salle, et sur un échantillon bruité le souffle resté dans la queue peut alors s'entendre davantage, autour de la note.
NOISY LIBRARY mesure ce souffle dans la queue de chaque note et le baisse seulement dans les bandes des partiels de la
note (jusqu'à 24 dB) ; l'attaque et la note elle-même ne sont pas touchées. Désactivé par défaut ; utilisé par le
prochain MAKE (et par > PROCESSED).
Depuis la 11.3.5, c'est un réglage **NOISY 0-100 %** : **50 %** correspond au NOISY LIBRARY ci-dessus. **Au-dessus de
50 %** (en orange), il est plus fort - le souffle baissé jusqu'à 40 dB, plus tôt dans la queue, et DENOISE plus
profond entre les partiels - mais il peut emporter des harmoniques et de la résonance avec le souffle : le souffle qui
tombe sur un partiel ne peut pas être distingué de la note. Gardez le réglage le plus bas qui vous paraît propre, en
comparant > ORIGINAL et > PROCESSED ; un peu de bruit restant vaut mieux qu'un piano qui perd sa profondeur. La version
DRY produite garde son pourcentage NOISY.

**DRY / DENOISE / BODY est facultatif** (10.9.5) : un traitement complémentaire d'un set **déjà enregistré**. Terminez
votre mapping et faites d'abord **SAVE SAMPLES** — MAKE travaille sur les échantillons qui sont dans le .wptl du set (s'ils
n'y sont pas encore, un message le dit). Vous pouvez passer à tout moment des échantillons d'origine aux échantillons
traités.

**Les versions du piano** (10.9.8) : un piano a jusqu'à **quatre versions — ORIG., V1, V2, V3**. Une version,
c'est **tout le piano** (tous les micros), et **chaque version garde ses propres réglages** : mapping, options d'EDIT et
tous les réglages de la fenêtre principale — réglez V1 à l'oreille (AUTO COLOR, BALANCE...) sans toucher à ORIG.

**Le bouton DRY / DENOISE / BODY...** (deuxième rangée d'EDIT, après FLAC) ouvre le panneau ; on écoute le **micro
sélectionné** en haut, et MAKE traite tous les micros :

1. **Écoutez d'abord.** Choisissez une **KEY** (touche) et une **VELOCITY**, puis comparez **> ORIGINAL** et
   **> PROCESSED** (le même bouton une deuxième fois arrête). **A6** par défaut : **c'est dans l'aigu que la salle
   s'entend le plus facilement**, là où les harmoniques sont rares et les notes courtes (sans échantillons de
   relâchement, la fin d'une note aiguë, c'est surtout la salle). Avec **SHOW BY MIDI** coché, la touche que vous jouez
   (et sa vélocité) est choisie. L'échantillon s'entend tel quel, sans la Recorded Room.
2. **MAKE** (10.9.8 : **tous les micros**, l'un après l'autre, chacun avec sa propre mesure AUTO BODY) traite tous les
   échantillons dans le `.wptl` du piano, à côté des originaux (11.4.6 ; avant : `<nom>-dry.wptl`, `-dry2`, `-dry3`) (même
   chiffrement, même mot de passe). En arrière-plan, avec une barre de progression, et **STOP** à côté de MAKE pour
   annuler : rien n'est écrit. **Les échantillons d'origine ne sont jamais modifiés**, et MAKE repart toujours d'eux
   (jamais de « dry sur dry »). Le piano joue ORIG. : MAKE fait la première version libre. Le piano joue Vn : MAKE
   demande s'il faut **remplacer** Vn (ses réglages restent) ou faire une **nouvelle version** à côté, pour comparer
   des traitements. À la fin, le piano joue la version faite : réglez-la à l'oreille et faites **SAVE**.
3. **PIANO PLAYS : ORIG. | V1 | V2 | V3** — la version que joue tout le piano (aussi après le nom de
   l'instrument, dans le titre de la fenêtre principale : cliquez dessus). Chacune avec ses propres réglages : une
   version jamais enregistrée part de ceux d'ORIG. Changer de version propose d'abord d'enregistrer les modifications. Depuis la 11.2.3, chaque instrument revient
   avec la dernière version jouée (choisi à nouveau dans la liste, ou au retour du mode HOST).
   **Delete...** supprime une version qui ne joue pas (ses échantillons et ses réglages ; les originaux et les autres
   versions ne sont pas touchés). Changer ne remesure pas AUTO BODY.
4. **Refaites ensuite une capture du Piano Model (.srpiano), puis relancez les AUTO CAL de Resonance et de Recorded Room** :
   ils avaient été mesurés sur le son avec sa salle. L'AUTO CAL de la Recorded Room ne trouve alors plus de salle et **décoche
   Recorded Room** (10.9.9) : placez le piano dans la salle voulue avec la REVERB (ALGO ou IR).

**11.4.4 — les versions s'appellent V1 / V2 / V3** (ex-DRY 1-3) : une version peut être fusionnée (MERGE MICS), corrigée
en phase ou seulement débruitée. Les fichiers de réglages gardent leur nom (`Nom.dry.ptlset`, `Nom.dry2.ptlset`...).

**11.4.6 — un seul fichier pour tout le piano** : les versions V1 / V2 / V3 sont écrites dans le `.wptl` du piano lui-même
(des entrées à elles, même chiffrement, même mot de passe), plus dans des fichiers `-dry*.wptl` à côté. Un piano dont les
versions sont encore dans des fichiers séparés propose, une fois à son ouverture, de les y ranger (copiées telles
quelles ; ses propres anciens fichiers vont à la Corbeille). Une version refaite ou supprimée laisse de la place
inutilisée ; dès qu'un quart du `.wptl` ne sert plus, il est réécrit tout seul. Survolez le badge de version, ou ouvrez
son menu, pour lire où sont les échantillons (« Samples: NOM.wptl (ORIG. + V1 + V2, 0.9 GB) »). SAVE AS sous un nouveau
nom, SAVE SAMPLES AS, Rename et Move to the Trash emmènent les versions.

**11.4.4 — PHASE FIX** (panneau DRY, sur la ligne DRY ; allumé = actif) : un sample dont les canaux gauche et droit sont
décalés dans le temps bien plus que ceux de ses touches voisines perd sa fondamentale quand les canaux se rejoignent
(mono, un MIX étroit, la salle) - une note creuse. MAKE mesure chaque sample de chaque micro dans le grave (sous 300 Hz,
jusqu'à 500 Hz pour les notes au-dessus de D4 : leur fondamentale), le compare aux touches autour (3 de chaque côté, la
même touche exclue) et recale le grave d'un sample qui perd plus de 2 dB en mono et 1,5 dB de plus que ses voisines -
les aigus, donc l'image stéréo, intacts. Un recalage qui ne gagne pas 1 dB, ou un son diffus (la salle), laisse le
sample tel quel. Le message de MAKE et l'infobulle de PHASE FIX nomment les touches recalées (et celles laissées). Ne
s'entend pas avec > PROCESSED (il faut le micro entier) : MAKE, puis comparer ORIG. et la version. Pour la phase seule :
DRY 0 %, DENOISE 0 %.

**11.4.4 — MERGE MICS** (deuxième ligne de SAMPLER EDIT) : les micros entendus dans le MIX mélangés comme le MIX les joue
(niveau, PowerPan, WIDE, délai, chacun depuis son propre départ) en un sample stéréo par frappe. **Vers un micro libre** :
les fichiers vont dans `<set> - MERGED MIC n/` à côté du set (SAVE SAMPLES les met dans le .wptl), les zones sont des
copies de celles du premier micro, et le MIX joue MIC n seul (rallumez les autres pour comparer ; UNDO le retire).
**Vers une version V1-V3** : l'original reste en ORIG. La fenêtre reste ouverte à côté du MIX et le suit (état de chaque
micro, sa part, les frappes fusionnées) : **OPEN MIX** ; **SWITCH ON ALL** quand moins de deux micros sont entendus. Une
frappe dont la couche diffère sur un autre micro est fusionnée avec la couche qui joue à sa vélocité ; **SAME LAYERS**
d'abord donne la fusion la plus fidèle (la fenêtre le dit en orange). Écoutez avec MIX allumé dans EDIT : ce que vous
entendez est ce qui est fusionné. **SWAP MICS** : clic droit sur un bouton MIC pour échanger deux micros (samples,
versions, réglages du MIX).
**11.4.5 — le niveau de la fusion** : la fenêtre MERGE MICS dit le volume de la fusion par rapport au premier micro
seul (« Level of the merge: +4.5 dB against MIC 1 alone »), mesuré comme MERGE mixe sur ~24 frappes, de nouveau à chaque
changement du MIX (orange au-delà de +6 dB). **MATCH MIC n** baisse tous les micros entendus dans le MIX d'autant, leurs
proportions gardées - seul le MIX change. MERGE fusionne toujours exactement ce que joue le MIX. La règle en ajoutant
des micros à 0 dB : le même sample sur 2 / 3 / 4 / 5 micros +6 / +9,5 / +12 / +14 dB ; de vrais micros différents
environ +3 / +5 / +6 / +7 dB. Rien ne sature (une marge commune, rendue à la lecture). La fenêtre principale affiche
« Sampler: 2816 samples (1408 heard) » quand des micros sont éteints dans le MIX.

**Formats.** Les échantillons d'origine restent exactement tels qu'enregistrés. Les échantillons -dry sont toujours en
**FLAC 24 bits** (sans perte), à la fréquence de l'original, même quand les originaux sont en 16 bits : une fois la
salle et le souffle retirés, les fins de notes descendent sous le plancher du 16 bits (−96 dB), et seul le 24 bits les
garde propres. Un -dry fait à partir d'échantillons 16 bits est donc plus gros que le conteneur d'origine (environ le
double) ; le message de MAKE affiche les deux tailles.

**Sécurité.** S'il manque les échantillons d'une version (un ancien fichier -dry déplacé ou supprimé), ou qu'il lui manque un échantillon, l'original est joué (le
panneau le dit) ; la version choisie reste et revient avec le fichier. Un `<nom>-dry.wptl` à côté du `.wptl` est
retrouvé tout seul. Les instruments sauvés en 10.9.0 s'ouvrent dans les versions précédentes avec leurs échantillons
d'origine.

**Les fichiers des versions** (10.9.8). SAVE écrit la version jouée dans son propre fichier — `Nom.ptlset` pour ORIG.,
`Nom.dry.ptlset`, `Nom.dry2.ptlset`, `Nom.dry3.ptlset` pour V1 à V3 — à côté des échantillons. Vous n'avez jamais à
vous en occuper : la liste affiche **Nom** une seule fois, et **Rename**, **Move to the Trash** et **SAVE AS** sous un
nouveau nom emmènent les versions. Rename garde le nom des échantillons (`.wptl`), que toutes les
versions utilisent. Un instrument enregistré avant la 10.9.8 avec des micros en -DRY s'ouvre comme il a été
enregistré ; choisissez ORIG. pour les remettre sur les originaux.
**Une librairie protégée** : ses instruments et leurs versions ne sont jamais écrasés — SAVE AS sous votre propre nom
(les versions suivent).

### Rendre les fondamentales cohérentes : AUTO BODY (10.9.3)

Un vrai piano a une proportion logique entre la **fondamentale** de chaque note et ses harmoniques supérieures : très
basse dans le grave (sur A0, la fondamentale est 40 à 50 dB sous les harmoniques — normal sur tous les pianos), haute
dans l'aigu, et qui baisse un peu du pp au ff (une frappe plus forte fait monter les harmoniques aiguës). Cette
proportion, touche par touche, fait partie de ce qui distingue un piano d'un autre du même modèle. Les enregistrements
la cassent : une couche enregistrée un autre jour, des micros proches, un mode de la salle. **AUTO BODY** la mesure sur
chaque échantillon (la fondamentale contre les harmoniques 2 à 8, de 100 ms à 0,6 s après la frappe, 1,5 s dans le
grave) et ramène chaque fondamentale — sa seule bande — vers **la proportion cohérente du piano lui-même**. Aucun autre
piano ne sert de référence : le piano se corrige à partir de lui-même.

Dans le même panneau (le bouton s'appelle maintenant **DRY / DENOISE / BODY...**) :

- **BODY : OFF | LAYERS | LAYERS + KEYS.** **LAYERS** rend cohérentes entre elles les couches de chaque touche (une
  progression commune du pp au ff, prise sur les touches voisines) ; le niveau de chaque touche — son caractère — est
  gardé. C'est le choix sans risque. **LAYERS + KEYS** rapproche aussi chaque touche de ses voisines : le piano devient
  plus égal (ça corrige aussi les micros et la salle), au prix d'une partie de son caractère — écoutez tout le piano.
  Au plus ±6 dB.
  **Choisissez d'abord LAYERS** (10.9.5) : un vrai piano n'est jamais égal — certaines notes chantent plus, les
  registres et le passage des cordes filées aux cordes simples diffèrent — et ces petites différences font une grande
  part de son réalisme ; LAYERS les garde. Réservez **LAYERS + KEYS** à un enregistrement inégal d'une touche à
  l'autre à cause de l'enregistrement lui-même (un micro qui creuse un registre, un mode de la salle qui gonfle
  quelques notes, des touches enregistrées un autre jour).
- **AMOUNT** (0–100 %) : la part de la correction mesurée qui est appliquée (une accolade relie AMOUNT et GLOBAL à BODY).
- **GLOBAL** (0 à +6 dB) : ajouté à toutes les fondamentales après AUTO BODY — le manque que partagent les micros
  proches (la fondamentale est rayonnée par toute la table d'harmonie et se forme à distance). En entier jusqu'à C5,
  jusqu'à rien à C7, comme le BODY de la fenêtre principale. Marche aussi avec BODY sur OFF. Un piano demande souvent
  moins de volume ensuite : une partie de ce qu'on perçoit comme le volume, c'est la fondamentale.

La ligne sous la touche donne la correction de l'échantillon choisi (**BODY +2.8 dB** = sa fondamentale est remontée,
**−3 dB** = baissée ; la mesure prend quelques secondes la première fois), et **> PROCESSED** la fait entendre.
**MAKE** l'écrit dans le -dry avec DRY et DENOISE (ou seule, avec DRY et DENOISE à 0) : rien à calculer quand vous
jouez. L'attaque reste l'originale : le changement s'ouvre en fondu depuis la frappe, sur 30 ms. Quand une fondamentale
remontée pourrait faire passer une frappe au-dessus de 0 dBFS, tout le -dry du micro est écrit plus bas d'une seule
valeur, rendue à la lecture : rien n'écrête, l'équilibre reste. Un -dry fait en 10.9.2 ou avant n'a pas de BODY :
refaites MAKE. Relancez ensuite AUTO COLOR et BALANCE comme d'habitude.

### De la banque brute au piano fini (10.9.3)

Chaque étape mesure ce que la précédente a laissé : l'ordre compte (10.9.5 : DRY est facultatif).

1. **Importez** les échantillons ; **FILL GAPS** si des touches n'en ont pas, puis **ALIGN ATTACKS**.
2. Une **capture du Piano Model** (.srpiano).
3. **AUTO DYN1** ou **AUTO DYN2** (et le réglage Samples qu'il conseille), **RANGE** si besoin, **FIX STEPS**.
4. **AUTO COLOR**, **BALANCE**, **AUTO RELEASE** (il demande la dernière touche étouffée), **LEVEL / AUTO**.
5. **SAVE SAMPLES**, puis enregistrez le preset.
6. Dans la fenêtre principale : les **AUTO CAL** de Resonance et de Recorded Room, puis la salle — **ALGO** ou une
   **IR** (REVERB) ; **TEMPERAMENT** si besoin.

**En option, une version dry** : une fois les échantillons et l'instrument enregistrés, **DRY / DENOISE / BODY**
(BODY : **LAYERS** d'abord), **MAKE** (tous les micros : le piano joue alors V1) ; puis une nouvelle **capture du
Piano Model** et de nouveau les **AUTO CAL** (ils avaient été mesurés sur le son avec sa salle), et **SAVE** : V1
les garde, ORIG. garde les siens.

---

## 6. Les réglages de chaque touche

Choisissez une touche (ou plusieurs zones) et utilisez les boutons du panneau de touche. Ils s'appliquent à toutes
les couches des touches choisies.

| Bouton | Ce qu'il fait |
|---|---|
| **Gain** | Niveau de la touche, −24 à +12 dB (BALANCE l'écrit) |
| **Dynamics** | 100 % = la plage dynamique du piano de référence. Moins : plage plus étroite (notes douces plus fortes) ; plus : plus large |
| **Attack** | Temps de montée, 0 = l'échantillon tel qu'enregistré |
| **Decay** / **Sustain** | Temps pour atteindre le niveau Sustain ; 0 = l'extinction naturelle de l'échantillon |
| **Release** | 0 = **Auto** (le modèle d'étouffoirs de PianoToLife ; sans étouffoir au-dessus de Undamped Keys Above) ; un temps en ms ; tout à droite = **Infinite** (sans étouffoir : touches aiguës non étouffées) |
| **Tune** | Accord fin en cents. **ALL 0** (10.9.4, au bout de la ligne) : le Tune de toutes les touches revient à 0, la hauteur des samples tels qu'enregistrés (une étape UNDO) |
| **Pan** (10.9.9) | La place de la touche à gauche / à droite, de **L 100 %** à **R 100 %** : un côté est baissé, rien n'est mélangé, l'image stéréo de la note est donc gardée. Cliquez sur la valeur pour la taper (« L 12 », « R 8 », « C »). **ALL C** : toutes les touches au centre (une étape UNDO). Enregistré dans l'instrument, chaque version a le sien. À ne pas confondre avec **BALANCE** (le volume entre les touches) |
| **Pan AUTO** (10.9.9, facultatif) | Pour les prises dont les touches voisines ne sont pas à la même place (micros espacés, peu d'harmoniques dans l'aigu). Il mesure la gauche / droite de chaque touche et trouve la ligne propre du piano du grave à l'aigu — **sa pente et ses extrémités sont gardées, aucune position de micros n'est devinée**. Seules les touches nettement hors de cette ligne reçoivent un Pan qui les y ramène (6 dB au plus) ; les autres reviennent au centre. La fenêtre de résultat donne la ligne trouvée et a un **AMOUNT** (70 % par défaut, entendu aussitôt en jouant). **Ne convient pas à toutes les prises** : écoutez avant et après, Cmd/Ctrl+Z si les places sonnaient plus naturelles telles qu'enregistrées. Rien ne change quand le piano ne montre pas de ligne nette |
| **LP** + fréquence + **LP Vel** | Passe-bas optionnel par voix ; LP Vel assombrit les notes douces (jusqu'à 3 octaves plus bas à 100 %) |
| **Undamped** | Undamped Keys Above, pour tout le piano (le réglage de la fenêtre principale, synchronisé) : les touches au-dessus n'ont pas d'étouffoir |

---

## 7. Enregistrer et gérer les sets

| Bouton | Ce qu'il fait |
|---|---|
| **NEW** | Un set vide (le set ouvert n'est pas modifié sur le disque) |
| **Nom** (sous le titre) | Cliquez pour **RENOMMER** le set et son fichier d'échantillons (10.9.8 : un instrument qui a des versions DRY est renommé avec ses versions, et ses échantillons gardent leur nom) |
| **SAVE SAMPLES...** (10.6.0, anciennement SAVE SET) | Fabrique l'instrument : les échantillons vont dans un conteneur chiffré (`.wptl`) de votre bibliothèque, réécrit seulement quand les échantillons changent. **Le mapping et tous les réglages sont enregistrés dans l'instrument** (`.ptlset`, **SAVE AS** dans la fenêtre principale) et dans la session, tels que vous les entendez. **11.4.0** : pendant la sauvegarde, le bouton devient **STOP SAVING** - le fichier en cours d'écriture est abandonné, les échantillons déjà dans le set ne bougent pas |
| Variantes | Une version brillante et une version sombre des mêmes échantillons sont simplement **deux instruments** (`.ptlset`) sur le même `.wptl` - SAVE AS sous un autre nom (SAVE AS VARIANT est retiré ; les anciennes variantes s'ouvrent toujours) |
| **PICTURE...** (10.6.0) | L'image de la banque d'échantillons (PNG / JPEG, comme le fond d'écran d'un instrument Kontakt), gardée chiffrée dans son `.wptl` et affichée dans la fenêtre principale à la place de la photo des cordes, pour tous les instruments de ces échantillons. Elle se retire depuis le même menu |
| **PASSWORD...** | Protège EDIT par un mot de passe (jouer le set ne le demande jamais). Vide = pas de mot de passe |
| **CLEAR ALL** (10.4.3) | Vide tout le set (toutes les touches, tous les micros), après un avertissement qui donne le nombre d'échantillons. UNDO le remet ; les fichiers ne sont pas touchés |
| **DELETE** | Supprime les zones sélectionnées (voir le tableau plus haut) |
| **EXIT** (10.9.9, anciennement BACK) | Revient à la fenêtre principale. Avec des modifications non enregistrées (**\*** dans la boîte PRESET), il demande d'abord : **Save and exit** (enregistrer et sortir), **Exit without saving** (rien n'est perdu : les réglages restent jusqu'à ce que vous chargiez autre chose) ou Cancel |

Un set enregistré sur Mac s'ouvre sur Windows et inversement. Enregistrer un preset en mode SAMPLER crée un **preset
`[SAMP]`** qui contient le mapping et le modèle de résonance ; seuls les échantillons (`.wptl`) restent à part.

---

## 8. La fenêtre MIX : micros et streaming

### Micros

Chacun des 5 micros a sa tranche : **nom** (double-clic pour renommer), **ON** (un micro éteint n'est pas chargé :
ni mémoire, ni CPU), **solo**, **mute**, **L↔R** (inverse l'image stéréo : vue du pianiste ou du
public), **niveau**, **Stereo** (10.8.1, voir plus bas), **WIDE**, **délai** (pour aligner un micro
lointain sur les micros proches, ou garder son retard naturel de salle) et un indicateur **TRUE PEAK** (rouge = il a
saturé ; cliquez pour le remettre à zéro). Mixages tout prêts : **Close**, **Player**, **Hall** (toucher un réglage
le fait passer en Custom).

**Stereo** (10.8.1, à la place de Pan et Width) : deux points, **L** et **R**, montrent où vont le canal gauche et le
canal droit du micro. Glissez un point ; glissez entre les deux pour déplacer toute l'image. Écartés = tel
qu'enregistré ; rapprochés = une image plus étroite à placer où vous voulez ; croisés = inversée (bleu, L↔R allumé —
L↔R les croise) ; superposés = un seul point **M**, un micro mono à cet endroit (tirez à gauche ou à droite pour les
séparer). Double-clic : tel qu'enregistré. Le texte dessous donne le centre et la largeur. L'image se déplace à
puissance constante, sans perte de niveau (l'ancien Pan était une balance qui baissait un côté). **WIDE** (100–200 %)
élargit l'image au-delà de l'enregistrement (un clic pour taper une valeur, double-clic = 100 %). Les anciens instruments sont convertis (même place ; un pan ou une
largeur modifiés peuvent sonner un peu différemment).

**ALL MICS TRUE PEAK** surveille les 5 micros ensemble. **BODY** règle la taille perçue du piano (aussi sur la
fenêtre principale).

### Streaming

Les grands sets sont joués depuis le disque : seul le début de chaque échantillon reste en mémoire.

| Réglage | Ce qu'il fait | Par défaut |
|---|---|---|
| **Disk** | Où sont vos échantillons : Auto (mesuré), SSD, HDD, Slow | Auto |
| **Preload** | Début de chaque échantillon gardé en mémoire ; Auto suit le disque (SSD 16 Ko, HDD 64 Ko, Slow 128 Ko) | Auto |
| **Cache** | Mémoire partagée par les voix qui jouent, pour ce qui vient du disque ; plus grand = moins de décrochages avec beaucoup de voix | 128 Mo |
| **Per key** | Combien de frappes d'une même touche peuvent sonner ensemble (notes répétées sous la pédale) | 4 |
| **Voices** | Polyphonie, tous micros confondus (2 micros = 2 voix par note). Une fois atteinte, la voix la plus faible s'éteint en 8 ms | 256 (Max 512) |
| **Test again** | Mesure le disque à nouveau (par exemple après avoir déplacé les échantillons) | |

**LIBRARY** choisit le dossier de vos sets (mettez-le sur votre disque le plus rapide). Avec l'option de copie,
SAVE SAMPLES copie les échantillons dans un dossier `Samples` à côté du set.

---

## 9. Jouer le sampler

En mode SAMPLER, les moteurs de PianoToLife jouent sur vos échantillons :

- **Résonance sympathique**, avec le Piano Model (`.srpiano`) du piano : capturez-en un depuis votre set (Capture),
  pour que la résonance ait la couleur de votre piano. En mode SAMPLER, la capture lit directement les échantillons,
  hors temps réel, aux centres de vos couches : quelques minutes au lieu d'un enregistrement en temps réel. **NEED NEW SR?** (11.1.1) : le voyant au bout de la ligne Piano Model passe à l'orange ou au rouge quand le mapping a changé depuis la capture (niveaux, balance, COLOR, MIX des micros) ; cliquez dessus pour le détail et **Check by ear** (Manuel d'utilisation, section 6).
- **Sustain** : toujours Host Sustain en SAMPLER, avec une **demi-pédale** native sur les voix elles-mêmes
  (Progressive, ou Switch pour les pédales tout-ou-rien). La pédale tonale fonctionne.
- **Una corda** : simulée sur chaque voix (niveau et partiels d'une vraie una corda, plus le halo de la corde non
  frappée). Depuis la 10.8.0, **cliquez sur la pédale SOFT** (*settings*) pour régler son **LEVEL** (combien plus
  doux) et son **TONE** (combien plus sombre) selon votre goût et votre piano — 0 = tel que mesuré.
- **AUTO CAL de la Recorded Room** (10.8.0, appelée Ambience avant la 10.9.3) : mesure la salle de vos échantillons dans leur propre son et place tout ce que
  PianoToLife ajoute dans la même salle (Room **Auto**) — voir le [Manuel d'utilisation](MANUEL.md).
- **Relâchement** : les étouffoirs de PianoToLife ; avec un clavier qui envoie une vélocité de relâchement, un
  relâchement lent pose l'étouffoir plus tard (voir Keyboard Note-Off Floor et Curve dans la partie KEYBOARD).
- **Notes répétées** : une nouvelle frappe ne coupe pas la précédente (Per key dans MIX). **11.9.3** : une frappe plus douce la laisse
  sonner, un peu plus bas ; une frappe aussi forte ou plus forte la baisse beaucoup plus, pour que les deux ne se creusent plus l'une
  l'autre (un son de flanger).
- **Répétition de piano réel (REP)**, sous CAL : au lieu des round robins des anciennes banques d'échantillons
  (plusieurs enregistrements de chaque note, joués à tour de rôle), chaque frappe reçoit les petites différences d'un
  vrai piano — niveau, brillance, extinction, attaque, un très léger désaccord dans le grave, et la montée d'une
  touche refrappée pendant qu'elle sonne — mesurées sur la référence choisie (Grand D / Grand B / Upright).
  Désactivé par défaut ; enregistré dans les presets ([Manuel d'utilisation](MANUEL.md#répétition-de-piano-réel-rep)).
- **Accord** : SR Transpose, SR Fine Pitch et SR A4 Tuning agissent sur le sampler ; le tempérament : **TEMPERAMENT**
  (ci-dessous).
- **BODY** : la taille perçue du piano.

**Détecteur de couches** (à côté de Capture) : joue une note aux 127 vélocités et liste les vraies couches du piano,
pour vérifier un set. **LEVEL TEST** : joue A0, C2, C4, C6 et C8 à la vélocité 127 et indique si le piano sature.

### Tempérament et diapason (10.9.4)

**TEMPERAMENT** (fenêtre principale, sur la ligne SR A4 Tuning — pas dans EDIT, donc utilisable sur un set protégé
par mot de passe) mesure le tempérament dans lequel vos samples ont été enregistrés, à partir de la hauteur de chaque
touche, et vous permet de jouer le piano dans un autre. **Les samples ne sont jamais modifiés** : chaque touche reçoit
un décalage ajouté à son Tune, et la résonance sympathique suit (chaque corde libre, et la force avec laquelle elle
répond).

- **Temperament** : *Original (as recorded)*, Equal, Pythagorean, Just intonation, Werckmeister III, Kirnberger III,
  Vallotti, Young, Meantone 1/4, 1/3, 1/5, 1/6 et 2/7 comma ; en bas de la liste, **Load a Scala file (.scl)...**
  (12 notes par octave, qui se répètent à l'octave) et **Export as a Scala file (.scl)...** (le tempérament joué ; le
  stretch et le A4 ne font pas partie d'un fichier Scala).
- **Tonic** : la tonalité sur laquelle le tempérament est construit (ses accords les plus purs).
- **Stretch** : 100 % = le stretch avec lequel ce piano a été accordé (mesuré), 0 % = aucun (chaque octave exacte),
  jusqu'à 200 %.
- La ligne d'état (11.1.2) dit de combien bougent les **aigus** et les **graves**, chacun dans son sens : un
  stretch monte toujours un côté et descend l'autre.
- **Diapason A4** : le même réglage que SR A4 Tuning ; **RESET** remet le A4 auquel le piano a été enregistré.
- **AS RECORDED** : retour au tempérament, au stretch et au A4 de l'enregistrement.
- **Le tableau** : pour chacune des 12 notes, en cents par rapport au tempérament égal (La = 0), **Recorded** (mesuré
  sur les samples, de La 2 à Do 6), **Played** et **Shift**. **Cliquez une valeur de Shift pour taper la vôtre**
  (−60 à +60) : le tempérament devient **Custom (edited)**, enregistré avec le set. En dessous : le stretch enregistré
  (Do 2 à Do 7) et le tempérament le plus proche de l'enregistrement (par exemple *closest to Equal, 1.5 c rms*).
- **FIX KEYS** (11.3.0) : pour un piano enregistré avec des touches fausses. L'écart propre à chaque touche, en dehors
  du stretch du piano et du tempérament dans lequel il a été enregistré, est mesuré (sur une courbe lissée passant par
  ses voisines) et corrigé. La correction est gardée à part et affichée à côté du Tune de la touche dans EDIT
  (*fix +x.x*) ; votre Tune n'est pas modifié. Elle joue avec tous les tempéraments sauf *Original (as recorded)* :
  AS RECORDED fait entendre le piano tel qu'enregistré. Les touches mal mesurées ne sont pas touchées. **CLEAR FIX**
  retire les corrections. Les deux sont des étapes UNDO ; les corrections sont enregistrées avec le set. **Stretch
  100 %** avec FIX KEYS est conseillé : un bon accordeur garde le stretch que demandent les cordes du piano, et FIX KEYS
  ne retire que les touches qui s'en écartent. Equal + Stretch 0 % donne un tempérament égal exact avec des octaves
  exactes, un accord théorique.

Sans FIX KEYS, chaque touche garde ses petites différences (un accord réel n'est jamais parfait) ; seuls le tempérament et le
stretch changent. Le tempérament est enregistré dans le set, les presets et les sessions ; chaque changement est une
étape UNDO nommée dans EDIT. Les pitch bends et les messages d'accord des fichiers MIDI ne sont pas utilisés. La
capture du Piano Model mesure toujours les samples tels qu'enregistrés : elle n'est jamais à refaire pour un
tempérament.

---

## 10. Fichiers et dossiers

| Fichier | Ce que c'est |
|---|---|
| `.ptlset` | **L'instrument** (comme un `.nki` Kontakt) : le mapping tel que vous l'entendez (vélocités, gains, réglages des touches, AUTO DYN, BALANCE...), le modèle de résonance et tous les réglages de PianoToLife. Toujours dans le dossier de son `.wptl`, qu'il désigne en relatif |
| `.wptl` | **Les échantillons** (comme un `.nkx` Kontakt), dans un conteneur chiffré (mot de passe si défini), avec l'image de la banque |
| `<nom>-dry.wptl` | **Les échantillons des versions avant la 11.4.6** (faits par DRY / DENOISE) : même chiffrement, FLAC 24 bits, à côté du `.wptl` ; depuis la 11.4.6 ils sont dans le `.wptl` (rangés quand c'est proposé). Facultatif : sans lui, les échantillons d'origine sont joués |

Depuis la 10.6.0, un piano échantillonné, ce sont **deux fichiers : le `.ptlset` et le `.wptl`**, dans le même dossier
de votre bibliothèque. En mode SAMPLER, **la liste PRESET affiche les instruments de votre bibliothèque** et le nom de
l'instrument s'affiche en grand au-dessus ; **SAVE** (10.7.1) enregistre vos changements par-dessus l'instrument
affiché, **SAVE AS** enregistre l'instrument à côté de ses échantillons sous un nouveau nom, et enregistrer par-dessus
un instrument d'**autres échantillons** demande d'abord (nouveau nom / remplacer / annuler). Un **clic droit sur la
boîte PRESET** renomme l'instrument ou le met à la Corbeille (seulement le `.ptlset` : ses échantillons restent) ;
**FOLDER** ouvre le dossier de l'instrument. Le
dossier de la bibliothèque est demandé la première fois que vous utilisez le SAMPLER (modifiable dans MIX > LIBRARY).
Un instrument rangé ailleurs s'ouvre par un **double-clic** (application autonome) ou en le **déposant sur la
fenêtre**. **PASSWORD...** (fenêtre principale) verrouille / déverrouille SAMPLER EDIT pour un set protégé. Les presets
`[SAMP]` des versions précédentes sont convertis en instruments la première fois (les anciens fichiers vont à la
Corbeille). Gardez le dossier d'un piano complet : il peut alors être déplacé ou sauvegardé tel quel.

**Échantillons introuvables** : si une session ou un preset désigne un piano dont les échantillons ont été effacés,
déplacés ou sont sur un disque non branché, une fenêtre propose de les **LOCATE** (PianoToLife retient le nouvel
emplacement) ou de **FORGET** ce piano (il n'est alors plus demandé).

---

## 11. Dépannage

| Problème | Solution |
|---|---|
| Un échantillon est sur la mauvaise touche ou octave | Vérifiez les zones orange dans le panneau latéral ; mettez la note dans le nom de fichier (`C4`, `060`) ; AUTO KEY activé |
| Deux couches sont dans le mauvais ordre | AUTO NAME avec les nuances dans les noms ; sinon déplacez-les à la main |
| Des marches en jouant crescendo (frontières orange / rouges) | AUTO DYN, puis FIX STEPS ; SOFT TIMBRE activé ; HARD TIMBRE pour une couche du haut trop sombre |
| Peu de couches : on entend encore le changement de sample à une frontière | XCOLOR (16), puis ALIGN ATTACKS ; vérifier avec LISTEN (10.6.3) |
| Le piano est trop brillant pour vous | HAMMER un peu sous 0 (−20 % est un bon départ) |
| Certaines touches plus fortes que leurs voisines | BALANCE ▸ Smooth (ou un piano de référence) |
| Un clic au début de certaines notes | ALIGN ATTACKS ; FADE IN pour les débuts coupés dans le son |
| Des notes en retard ou qui flottent entre les couches | ALIGN ATTACKS |
| Décrochages ou craquements avec beaucoup de notes | MIX : Test again, un Cache plus grand, un cran de Preload en plus, moins de Voices, ou les échantillons sur un SSD |
| Le piano sature | LEVEL ▸ AUTO ; surveillez TRUE PEAK dans MIX ; LEVEL TEST |
| « Sample set not found » | LOCATE le dossier, ou FORGET le piano |

Un clavier ou une banque qui se comporte à sa façon ? Contactez-moi avec une explication (un export du moniteur MIDI
est idéal).

---

## 12. Diffuser des pianos échantillonnés

Créer des sets avec PianoToLife et les jouer pour votre propre usage est gratuit. **Toute diffusion publique d'un
piano échantillonné fait pour le sampler de PianoToLife** (sets, fichiers `.ptlset` / `.wptl`, presets `[SAMP]`),
**gratuite ou payante, demande mon autorisation préalable.** Contactez-moi à
[pianotolife@outlook.com](mailto:pianotolife@outlook.com) avant de publier quoi que ce soit : nous mettrons en
place ensemble sa protection (conteneur chiffré, mot de passe, licence au nom de l'acheteur) et sa diffusion.
