# PianoToLife — Manuel d'utilisation

*Version 11.9.8 · [English version](USER_MANUAL.md) · Mapping du sampler : [Manuel du sampler](MANUEL_SAMPLER.md)*

PianoToLife fait **se comporter un piano virtuel comme un vrai** : les cordes qui résonnent par sympathie, la pédale
de sustain et la demi-pédale, les étouffoirs, le relâchement, l'una corda, les bruits de la mécanique. Ce manuel
explique comment il fonctionne, comment l'installer et ce que fait chaque partie de la fenêtre.

---

## Sommaire

1. [Un seul moteur de modélisation, deux sources de son](#1-un-seul-moteur-de-modélisation-deux-sources-de-son)
2. [Pourquoi le sampler n'utilise que des notes pédale levée](#2-pourquoi-le-sampler-nutilise-que-des-notes-pédale-levée)
3. [Installation et premier lancement](#3-installation-et-premier-lancement)
4. [Mode HOST : préparer votre piano](#4-mode-host--préparer-votre-piano)
5. [Mode SAMPLER](#5-mode-sampler)
6. [Piano Models : calibrer la résonance](#6-piano-models--calibrer-la-résonance)
7. [Résonance sympathique](#7-résonance-sympathique)
8. [Pédales](#8-pédales)
9. [Relâchement et étouffoirs](#9-relâchement-et-étouffoirs)
10. [Clavier, vélocité et moniteur MIDI](#10-clavier-vélocité-et-moniteur-midi)
11. [Bruits, corps, salle et sortie](#11-bruits-corps-salle-et-sortie)
12. [Presets, lecteur MIDI et affichages](#12-presets-lecteur-midi-et-affichages)
13. [CPU et performances](#13-cpu-et-performances)
14. [Dépannage](#14-dépannage)

---

## 1. Un seul moteur de modélisation, deux sources de son

PianoToLife a deux modes, choisis en haut de la fenêtre :

| Mode | D'où vient la frappe | Ce qu'ajoute PianoToLife |
|---|---|---|
| **HOST** | Un plug-in de piano que vous avez déjà (AU ou VST3), hébergé dans PianoToLife | Tout le moteur de modélisation |
| **SAMPLER** | Vos propres échantillons de piano, joués par le sampler intégré de PianoToLife | Le même moteur de modélisation |

Dans les deux modes, **les mêmes moteurs** agissent sur le son :

- la **résonance sympathique** de chaque corde libre, nourrie par le vrai son des notes que vous jouez ;
- la **pédale de sustain** et la **demi-pédale**, le rattrapage de pédale, la pédale tonale, le re-pédalage ;
- les **étouffoirs et le relâchement** : le feutre qui se pose sur une corde qui vibre encore, selon la vitesse de
  votre relâchement ;
- l'**una corda** (pédale douce) ;
- les **bruits de touche et de pédale**, le **Felt-Contact**, **BODY**, la **Recorded Room**, le **Piano Comp**, la
  **Reverb** et l'**Output Ceiling**.

Sur un vrai piano à queue, la résonance de sustain et la résonance sympathique sont **un seul et même phénomène** :
la pédale ne fait que lever tous les étouffoirs d'un coup.

| Ce que vous faites | Ce qui se passe dans le piano |
|---|---|
| Une touche tenue | Une corde est libre de vibrer |
| Un accord tenu | Quelques cordes sont libres |
| Pédale enfoncée | Toutes les cordes sont libres |
| Demi-pédale | Toutes les cordes sont libres, mais encore légèrement touchées par les étouffoirs |

PianoToLife modélise exactement cela, avec un seul moteur : c'est pourquoi les transitions, la demi-pédale et les
accords rattrapés par la pédale sonnent naturellement.

---

## 2. Pourquoi le sampler n'utilise que des notes pédale levée

Comme tout ce qui entoure la frappe est **modélisé**, le sampler n'a besoin que des **notes pédale levée** d'un
piano :

- les **échantillons pédale enfoncée** contiennent la résonance de tout l'instrument, *figée au moment de
  l'enregistrement*. PianoToLife construit cette résonance en direct, à partir des cordes réellement libres à chaque
  instant. Jouer les deux mettrait la résonance en double, et celle qui est figée ne suivrait pas votre pédale ;
- les **échantillons de relâchement** feraient double emploi avec les étouffoirs de PianoToLife, qui suivent la
  vitesse de votre relâchement et la pédale ;
- les **bruits de pédale et les échantillons de résonance** sont eux aussi modélisés, selon la course et la vitesse
  de la pédale.

C'est aussi pour cela qu'en mode HOST, PianoToLife vous demande de couper ces options dans votre piano (voir la
[partie 4](#4-mode-host--préparer-votre-piano)). Le résultat est **hybride** : le réalisme de vrais enregistrements
pour la frappe et son timbre, et un comportement physique, en direct, pour tout ce qui se passe autour, sans des
centaines d'échantillons en plus. Une banque pédale levée de 3 à 6 couches suffit.

Pour construire un piano à partir d'échantillons (import, mapping, couches, micros, streaming), voir le
**[Manuel du sampler](MANUEL_SAMPLER.md)**.

---

## 3. Installation et premier lancement

| | macOS | Windows |
|---|---|---|
| Système | macOS 14 ou plus récent, Apple Silicon | Windows 10 / 11, 64 bits |
| Formats | Audio Unit, VST3, application autonome | VST3, application autonome (ASIO) |
| Piano hébergé | AU ou VST3 compilé pour Apple Silicon | VST3 x64 |

Installez le paquet depuis la page [Releases](../../releases/latest), puis ouvrez PianoToLife dans votre DAW (comme
instrument) ou en application autonome. Dans l'application autonome, choisissez votre carte son et votre clavier MIDI
dans les réglages audio.

---

## 4. Mode HOST : préparer votre piano

1. Choisissez votre plug-in de piano dans la partie **HOST** (SCAN, la liste, **Plug-ins...**) et ouvrez sa fenêtre (**Show piano** / **Hide piano** une fois chargé, 10.7.1 : le piano reste chargé).

   **Plug-ins...** (10.9.6, appelé Add VST3 avant) gère la liste des instruments, comme un réglage de votre ordinateur
   (pas d'un preset) :
   - les VST3 trouvés dans les dossiers standards : choisissez-en un pour l'ajouter sans SCAN complet ;
   - **Other location...** : un .vst3 ou tout un dossier, n'importe où — il est **retenu**, et SCAN y cherche aussi ;
   - **Locations scanned** : décochez **Standard VST3 folders** pour ne scanner que vos emplacements ; cliquez l'un de
     vos emplacements pour l'oublier ;
   - **Remove from the list** : un instrument dont vous ne voulez pas (il reste aussi hors des prochains scans) ;
   - **FULL reset SCAN** : tout revient au départ (dossiers standards, vos emplacements oubliés, instruments retirés de
     retour), puis SCAN.
2. **Dans le piano hébergé**, coupez :
   - toute option de résonance *sympathique*, *de cordes*, *de sustain* ou *de pédale* ;
   - toute **réverbération, effet et compression** (salles, ambiance, égaliseur, limiteur, élargisseur) :
     PianoToLife écoute le son **sec** pour nourrir les cordes ;
   - ce que demande le **mode de pédale** (voir plus bas).
3. Réglez **Undamped Keys Above** sur la dernière touche à étouffoir de ce piano (souvent G6 sur un piano de
   concert) ; avec un piano à basses étendues, descendez la poignée gauche de **Sustain Free To** jusqu'à C0.
4. Chargez ou capturez le **Piano Model** de ce piano ([partie 6](#6-piano-models--calibrer-la-résonance)).

Besoin d'une salle ou de compression ? Utilisez le **Piano Comp** et la **Reverb** de PianoToLife : ils viennent
après la résonance, donc tout l'instrument passe dans la même salle.

### Modes de pédale (HOST)

| Mode | Le piano reçoit la pédale ? | Pour | À couper dans le piano |
|---|---|---|---|
| **Host Sustain** (par défaut) | Non : PianoToLife tient les notes | La plupart des pianos, y compris ceux dont on ne peut pas couper les échantillons de sustain | Bruits de touche / de relâchement, résonance sympathique |
| **Host Sustain (stacked)** | Non | Les pianos qui jouent un bruit d'étouffoir ou de relâchement à chaque refrappe, ou qui coupent sèchement une note refrappée sous la pédale | Comme Host Sustain |
| **Host Sustain (strict)** | Non | Les banques scriptées qui ignorent une refrappe plus douce d'une note tenue | Comme Host Sustain |
| **Pass-through** | Oui : le piano gère ses étouffoirs | Les pianos dont vous préférez la demi-pédale et le re-pédalage | Échantillons de sustain, résonance sympathique (garder demi-pédale et re-pédalage) |

En Host Sustain, une note refrappée sous la pédale se comporte comme un marteau sur une corde qui vibre encore : une
frappe plus douce sonne par-dessus la précédente, une frappe au moins aussi forte la remplace, et chaque frappe reçoit
son propre Note Off. Changer de mode de pédale relève les pédales jusqu'à ce que vous bougiez à nouveau la pédale.

---

## 5. Mode SAMPLER

Passez **HOST / SAMPLER** sur SAMPLER : le piano hébergé est mis de côté et le sampler de PianoToLife joue vos sets
d'échantillons. Choisissez un set dans la liste, réglez ses micros et son streaming dans **MIX**, et mappez de
nouveaux pianos dans **EDIT**.

En mode SAMPLER, la pédale fonctionne toujours en **Host Sustain**, avec une **demi-pédale** native sur les voix
elles-mêmes, et l'una corda est toujours en **Simu**. Vos choix du mode HOST sont gardés pour quand vous y revenez.

Tout ce qui concerne la construction d'un set est dans le **[Manuel du sampler](MANUEL_SAMPLER.md)**.

---

## 6. Piano Models : calibrer la résonance

La résonance suit les partiels exacts de chaque corde, d'après un **Piano Model** (`.srpiano`) du piano joué.
**Capturez un modèle pour chaque piano que vous utilisez** : avec le modèle d'un autre piano, beaucoup de cordes ne
correspondent plus.

**Capture** joue les 88 notes pédale levée, une par une, analyse leurs partiels, leur accord, leur inharmonicité et
leur extinction, et enregistre de courtes frappes à jusqu'à 8 vélocités placées au milieu des vraies couches du piano.
Elle se fait une seule fois. Sur un piano hébergé, dans l'application autonome (10.7.0), elle est **rendue hors temps
réel**, aussi vite que l'ordinateur le peut : le piano hébergé est prévenu qu'il rend hors ligne, comme pendant le
bounce d'un DAW, et s'il ne suit pas, la capture repart en temps réel (dans un DAW, elle joue en temps réel).
**Speed** (11.0.2, dans la fenêtre de capture) : **Auto** (le plus vite possible), **x4**, **x2** (hors ligne, plus
lent) ou **x1** (temps réel, le plus sûr). Si une capture doit être refaite ou se fige avec votre piano hébergé,
choisissez une vitesse plus lente : le piano a plus de temps pour lire ses samples sur le disque. Le choix est retenu.
En mode
SAMPLER, elle **lit directement les échantillons**, hors temps réel, aux centres des couches du set : quelques minutes.
La barre de progression reste jusqu'à ce que le nouveau modèle soit chargé et qu'AUTO CAL soit proposé.

**11.4.6 — le modèle suit le preset.** Une capture prend le nom du preset ou de l'instrument qui joue, et sa version
(« MY-PIANO V1 ») ; un nom n'est demandé que sans preset (Last Session, un nouveau piano). À la fin, une fois ses AUTO CAL
faits ou remis à plus tard, PianoToLife demande « Keep this Piano Model in ...? » : **SAVE** l'écrit dans le preset
(HOST) ou dans l'instrument et la version qui joue (SAMPLER) - il revient avec lui, il n'y a aucun fichier à garder. En
SAMPLER, chaque version garde son propre modèle : le menu des versions l'affiche (« V1 ... - model: MY-PIANO V1 »).
**EXPORT SR** (sous Load SR) écrit le modèle qui joue dans un fichier `.srpiano`, pour le garder ou le partager ;
**Load SR** en charge un dans le piano qui joue (SAVE le garde).

Avant la capture :

- réglez le piano **aussi fort que possible sans saturer** (**LEVEL TEST** joue A0, C2, C4, C6, C8 à la vélocité 127
  et vous le dit) ;
- **aucune réverbération, compression ni effet**, rien d'autre que la note seule (échantillons de relâchement,
  résonance et bruits coupés) ;
- la **courbe de vélocité** du piano **linéaire** ;
- de préférence les **micros proches** (utilisez la REVERB de PianoToLife, ALGO ou IR, pour la salle).

Chaque modèle est ramené au même niveau de résonance à son chargement ; chacun garde son caractère. Un modèle de piano
de concert est fourni.

**Détecteur de couches** : joue une note aux 127 vélocités et liste les vraies couches de vélocité du piano (export
en texte).
Mode HOST seulement (10.6.3) : en mode SAMPLER, les couches sont connues et déjà placées sur la référence par AUTO DYN,
donc ANALYSE et EXPORT sont masqués.
Depuis la 11.9.2, il lit aussi les pianos dont les notes ne partent pas à un instant parfaitement régulier (il y
trouvait une couche à chaque vélocité) ; la capture se sert de la même lecture : refaites celle d'un tel piano.

**Un piano hébergé trop fort** (11.9.2, HOST) : deux secondes après la dernière note, une fenêtre donne son niveau le plus
haut et de combien de dB le baisser **dans le piano lui-même**. Si son onde arrive déjà aplatie, la distorsion est faite
dans le piano et PianoToLife ne peut pas l'enlever : baissez de 6 dB, puis **TEST AGAIN** (le LEVEL TEST). Une fois le niveau
bon, refaites AUTO CAL. La fenêtre vient une fois par piano, jamais pendant que vous jouez, et se masque pour ce piano.

### NEED NEW SR? et Check by ear (11.1.1)

Un petit voyant au bout de la ligne **Piano Model** indique si le modèle correspond toujours à ce que vous jouez :
**vert** = à jour, **orange** = petits changements (une nouvelle capture est facultative), **rouge !** = nouvelle
capture conseillée, **gris ?** = le modèle n'a rien pour comparer (capturé avant la 11.1.1). Survolez-le pour le
détail ; cliquez dessus pour le détail et **Check by ear**. Il ne coûte rien en CPU (comparé une fois par seconde,
jamais dans l'audio).

- **SAMPLER** : la capture retient maintenant les réglages avec lesquels elle a été rendue — le set, le MIX des micros
  (niveau, pan, largeur, délai), COLOR et, touche par touche, le niveau (BALANCE comprise) et la balance gauche / droite
  — et les compare aux vôtres. Rouge : un autre set, le MIX d'un micro capturé ou une COLOR changés, ou beaucoup de
  touches modifiées (plus de 10, ou une seule de plus de 6 dB). L'accord des touches, le La et le tempérament ne sont
  pas jugés : la résonance les suit.
- **HOST** : le piano hébergé et son preset, comme à la capture (aussi pour les anciens modèles) ; pour les modèles
  capturés en 11.1.1, aussi les paramètres du piano (orange s'ils ont changé). Beaucoup de pianos ne déclarent pas leur
  preset à l'hôte : après en avoir changé, utilisez Check by ear.
- **Check by ear** : 9 touches (de E1 à A6) sont jouées en silence, en quelques secondes, exactement comme la capture
  les joue, et comparées au Piano Model : le timbre de chaque touche, le niveau entre les touches et la balance gauche /
  droite. Le voyant prend ensuite la couleur du résultat, et un tableau des écarts s'affiche. SAMPLER : partout, aussi
  dans un DAW ; HOST : dans l'application autonome (le piano hébergé rendu hors ligne, comme pour la capture). Une
  capture ne peut pas démarrer pendant ce temps. Depuis la 11.2.4, il suit SR A4 Tuning et Fine Pitch (un modèle vérifié loin
  de sa propre hauteur, à 350 Hz par exemple), et chaque contrôle est écrit touche par touche dans
  **Stems/last-check-by-ear.txt**.

### Diapason et tempérament (10.9.4)

**La résonance est toujours accordée comme le piano que vous entendez.** Chaque corde libre suit l'accord de sa
touche, et la force avec laquelle une note excite une autre corde est calculée sur les cordes telles qu'elles sont
accordées maintenant : avec un tempérament où une tierce est pure, ses cordes résonnent davantage, comme sur un vrai
piano.

**HOST : le diapason du piano hébergé est détecté.** La capture mesure le A4 du piano hébergé (sur son propre son, au
0,1 Hz près) et l'affiche dans **SR A4 Tuning** : un piano accordé à 437 Hz indique 437,0 Hz après la capture. Depuis la 11.1.5,
les partiels sont cherchés autour du A4 réglé avant la capture (SR A4 Tuning, Transpose, Fine Pitch), affiné sur le piano
lui-même : réglez SR A4 Tuning près du diapason du piano hébergé avant de capturer un piano accordé loin de 440 Hz (par
ex. 409 Hz). Un
Piano Model est enregistré à A4 = 440 Hz, il reste donc juste quand le diapason change : changez SR A4 Tuning avec le
diapason du piano hébergé (ou reliez-les avec **ASSIGN to AU** : c'est alors le piano hébergé qui donne la valeur et
PianoToLife ne la change jamais). Au chargement d'un Piano Model, SR A4 Tuning revient au diapason de sa capture. **Un preset ou une session
l'emporte** (11.0.2) : son SR A4 Tuning (par ex. 432 Hz) est gardé ; le diapason du modèle ne s'applique que s'il
laisse 440 Hz. Depuis la 11.1.0, un preset ou une session sauvé avec la 11.1.0 ou après garde son SR A4 Tuning quel qu'il
soit, 440 Hz compris (sans ASSIGN to AU). Depuis la 11.1.6, la fin d'une capture indique le A4 détecté quand il n'est
pas à 440 Hz, et le fichier .srpiano explique sa référence dans une ligne « tuningNote » (une capture SAMPLER garde
l'accord propre des samples et l'écrit dans « referenceA4Hz »).

**HOST : TEMPERAMENT** (11.0.2). Le bouton **TEMPERAMENT** (sur la ligne SR A4 Tuning) indique à PianoToLife le
tempérament réglé dans votre piano hébergé : les cordes de la résonance le suivent **sans nouvelle capture** (le piano
hébergé lui-même n'est pas modifié) :
- **Played in** : le tempérament réglé dans le piano hébergé — **Original (as captured)** par défaut (aucun
  changement : votre piano et son Piano Model, comme avant), Equal, tempéraments historiques, ou un **fichier Scala
  (.scl)** de 12 notes (**LOAD .scl...**), avec sa **tonique** (la tonalité sur laquelle il est construit) ;
- **Model captured in** : le tempérament dans lequel le Piano Model a été capturé (Equal pour la plupart des pianos),
  avec sa tonique ;
- une ligne affiche les 12 décalages en cents appliqués aux cordes. Gardé dans le preset et la session.

Les intervalles purs renforcent la résonance, comme sur un vrai piano : baissez Resonance Level si besoin. Le plus
exact : un Piano Model capturé dans le tempérament joué (**CAPTURE...**), puis Played = Original. Nommez chaque modèle
d'après son tempérament (par exemple *Mon Piano – Werckmeister III.srpiano*).

**HOST : l'accord du piano hébergé** (11.3.0). En mode HOST, TEMPERAMENT montre aussi l'accord du piano hébergé, mesuré
sur son Piano Model : le nombre de touches mesurées, son La 4, le tempérament le plus proche, son stretch (Do 2, Do 7) et
les touches qui s'écartent de sa courbe. Choisissez un tempérament dans **Tune it to** (avec sa tonique), réglez le
**Stretch** (100 % = le stretch avec lequel il est accordé) et **FIX KEYS** (l'écart propre de chaque touche retiré
aussi), puis **EXPORT .txt + .scl...** écrit la table des corrections : un `.txt` touche par touche, à reporter dans le
Tune de chaque touche du piano hébergé, et la même chose en Scala `.scl` + `.kbm` pour un piano qui charge les fichiers
Scala. **0.1 cent / 1 cent** : l'arrondi (certains pianos n'acceptent que des cents entiers). La ligne en dessous donne
la plus grande correction. PianoToLife ne modifie pas le piano hébergé lui-même.

**Fichiers MIDI** (11.3.0) : le pitch bend, les messages d'accord (RPN / NRPN, CC 6 / 38 / 96–101) et les SysEx des
fichiers MIDI sont ignorés par défaut : prévus pour un module de sons, ils désaccordaient le piano ou faisaient glisser
ses notes (vieux fichiers General MIDI). Menu de MIDI LOAD : *Ignore pitch bend, tuning (RPN / NRPN) and SysEx in MIDI
files*. Le clavier que vous jouez n'est jamais filtré.

**Fichiers MIDI sur un seul canal** (11.3.1) : tous les événements d'un fichier MIDI sont joués sur le canal 1, comme
le fait une piste MIDI d'un DAW. Certains fichiers mettent la pédale de sustain sur un autre canal que les notes (par
ex. les mains sur les canaux 8 et 9, la pédale sur le 3) : selon la règle MIDI, cette pédale ne tient aucune note, et le
piano sonnait sec pendant que la résonance sonnait. Menu de MIDI LOAD : *Play every channel of MIDI files on one channel*
(activé par défaut). Le clavier que vous jouez n'est jamais modifié.

**« PianoToLife cannot keep up »** (11.3.0) : quand du son est perdu pendant plusieurs secondes (blocs audio pas
calculés à temps), PianoToLife le dit, à part d'un vrai changement de fréquence de la carte son, avec quoi faire : un
buffer plus grand (Options > Audio), le mode d'alimentation ou le chargeur, les autres programmes fermés, la polyphonie
du piano hébergé. *Don't show again* le désactive.

**SAMPLER : TEMPERAMENT.** Le même bouton ouvre le tempérament de vos samples : mesuré, puis changé touche par touche
sans toucher aux fichiers — voir le [Manuel du sampler](MANUEL_SAMPLER.md#tempérament-et-diapason-1094). Une capture
en SAMPLER mesure toujours les samples tels qu'enregistrés, quels que soient le Tune, le tempérament ou le diapason.

**Vos Piano Models restent bons.** Ceux capturés avec les réglages par défaut jouent exactement comme avant (un ancien
modèle HOST est ramené à 440 en mémoire et SR A4 Tuning affiche son diapason ; le fichier n'est pas modifié). Ne
refaites que les modèles capturés en SAMPLER avec SR A4 Tuning, Transpose, Fine Pitch ou le Tune des touches modifiés,
ou en HOST avec SR A4 Tuning différent de 440 Hz.

---

## 7. Résonance sympathique

**La gamme duplex et le corps sont déjà dans le son.** Les sections duplex (aliquotes) d'un piano à queue sonnent avec
chaque note : elles font partie de la signature enregistrée de chaque piano, dans vos échantillons pédale levée
(SAMPLER) ou dans votre piano hébergé (HOST). La résonance sympathique est construite à partir de ce même son — la
capture du Piano Model le mesure — : elle porte donc la couleur duplex de votre propre piano, pas une couleur générique
ajoutée par-dessus. Le relâchement la simule aussi : quand l'étouffoir retombe, une partie de l'énergie passe dans les
cordes aiguës non étouffées et la gamme duplex, qui scintillent encore un instant. Le réglage **Ring** (section 9)
fait ressortir plus ou moins ce scintillement duplex des touches non étouffées.

Les réglages principaux :

| Réglage | Ce qu'il fait |
|---|---|
| **SYMPATHETIC RESONANCE** on / off | Tout le moteur (résonance et relâchement de PianoToLife) |
| **Resonance Level** | L'intensité de la résonance des cordes libres |
| **AUTO CAL** (10.5.0, à côté de Resonance Level) | Cale le 0 dB de Resonance Level sur le piano et le modèle de résonance chargés, en 3 s environ (A3 tenu sans le faire sonner, A4 joué une fois ; ne jouez pas pendant ce temps). La résonance garde alors le même niveau par rapport au son du piano, quels que soient le piano, son volume, le niveau du set ou le modèle. Le bouton s'allume quand une calibration est active et la ligne Piano Model l'affiche (par ex. AUTO CAL +4.8 dB) ; recliquez quand vous voulez pour recalibrer ; Resonance Level monte ou baisse toujours autour. HOST et SAMPLER gardent chacun leur calibration (la bonne s'applique quand vous changez de mode). Gardé dans le preset / la session ; DEFAULT remet les deux à 0. Après une capture, PianoToLife propose de le lancer sur le nouveau modèle. À relancer après un changement de piano, de volume ou de modèle |
| **Harmonic Balance** | La couleur de la résonance (partiels graves ↔ aigus) |
| **Fullness** / **Shimmer** | Combien les cordes libres répondent sur leurs partiels graves / aigus |
| **Undamped Keys Above** | Dernière touche à étouffoir : les cordes au-dessus sonnent librement, jamais étouffées. En SAMPLER, les touches au-dessus en release Auto n'ont pas d'étouffoir non plus ; le réglage est aussi dans le panneau de touche d'EDIT |
| **Sustain Free From / To** | La plage de cordes libérées par la pédale |
| **Inharmonicity** | L'étirement des partiels, tel que mesuré sur le piano |
| **Max Free Strings (CPU)** | Combien de cordes peuvent résonner en même temps |
| **Enable Multicore Processing** | Partage la résonance entre les cœurs du processeur (même son). Depuis la 10.9.1, c'est un réglage de votre ordinateur : **un preset ne le change jamais**, et une nouvelle instance démarre avec votre dernier choix (un projet de DAW garde le sien) |

Les réglages détaillés se replient dans un tiroir ; chacun affiche **Default** à sa valeur par défaut, et **DEFAULT**
les remet tous. **Full Piano = Piano Only + Half/rel/catch Pedal + Symp Res + Release + Noises + Room** (10.5.3 ; Room = la Recorded Room, appelée Ambience avant la 10.9.3 ; Half/rel/catch Pedal s'appelait Pedal FX avant la 10.5.6) : allumez une ou plusieurs parties
pour n'entendre qu'elles - elles s'additionnent ; aucune allumée, ou un clic sur **Full Piano**, = tout. **Half/rel/catch Pedal** = les
cordes que PianoToLife fait sonner pour la pédale (notes tenues par la mi-pédale, rattrapées tard, una corda) ; **Release**
comprend le Felt-Contact ; **Noises** = Key et Pedal Noise. Le choix est gardé dans le preset et la session - par exemple
une piste du DAW avec Piano Only + Half/rel/catch Pedal (vos micros préférés), une seconde avec le reste (des micros plus proches).
Comp, Reverb, EQ et Ceiling restent actifs.

**Silent Key** (à côté de SYMPATHETIC RESONANCE) : un appui silencieux lève l'étouffoir sans jouer de note, la corde
est alors libre de résonner. **≤ 1** (par défaut), **≤ 2**, **≤ 3** = les notes à cette vélocité ou moins ;
**Disklavier / N1** = aftertouch polyphonique 127 / 0 ; **Off** = aucun.

**PANIC** (10.4.2, entre Silent Key et DEFAULT ; depuis la 11.1.4, aussi dans la barre compacte) : arrête d'un coup tout ce qui sonne — notes bloquées, résonance, voix
du sampler, salle, cordes rattrapées (10.6.2) et lecteur MIDI — et envoie au piano hébergé All Notes Off, All Sound
Off et les pédales relevées.

**Une lecture part d'un piano propre** (10.6.2) : quand votre DAW démarre ou saute ailleurs (curseur déplacé, boucle),
et au PLAY / BOUNCE de l'application autonome, PianoToLife arrête ce qui sonne encore et remonte les pédales, puis
reprend celles que le DAW envoie : un même passage sonne toujours pareil, où que vous le lanciez. Le jeu en direct ne
change pas.

---

## 8. Pédales

- **Demi-pédale** : résonance et étouffement suivent la pédale de façon continue. **Half Pedal Damping Start / Full**
  règlent où les étouffoirs commencent et cessent de toucher les cordes.
- **Pedal Catch** : enfoncez la pédale juste *après* les notes, et les cordes qui sonnent encore nourrissent les
  cordes libérées, plus ou moins selon la rapidité du rattrapage. **Held** : l'épanouissement des touches encore
  tenues quand la pédale descend.
- **Pedal Release Time** (80 ms par défaut) : la remontée la plus rapide d'une pédale relâchée, pour qu'une pédale
  tout-ou-rien ne coupe jamais le son sèchement.
- **Sustain : Progressive / Switch** : Switch pour les pédales qui doivent fonctionner en tout-ou-rien (64 et plus =
  enfoncée).
- La **pédale tonale** fonctionne dans tous les modes.
- **Una corda** : **Simu** fait marcher la pédale douce avec n'importe quel piano (une note plus douce et plus ronde,
  adaptée à chaque piano, et le halo de la corde non frappée) ; **BP** envoie la pédale au piano pour ses propres
  échantillons d'una corda.
- **Una corda LEVEL / TONE** (10.8.0) : **cliquez sur la pédale SOFT** dans la vue des étouffoirs (elle porte le mot
  *settings*). **LEVEL** règle combien la pédale douce baisse le niveau des notes, **TONE** combien elle les assombrit
  (SAMPLER seulement : en HOST, le son du piano hébergé ne peut pas être filtré note par note). 0 = tel que mesuré sur
  un piano de concert, −100 % = aucun changement, +100 % = deux fois plus ; LEVEL règle aussi la corde non frappée.
  *settings* s'écrit en gras quand l'un des deux n'est pas à 0, et en grisé avec **BP**. Gardé dans le preset ; le
  **DEFAULT** de la pédale les remet à 0.

---

## 9. Relâchement et étouffoirs

Quand une touche est relâchée ou que la pédale remonte, le feutre se pose sur une corde qui vibre et l'étouffe
progressivement : un contact léger éteint d'abord les partiels aigus, un contact franc arrête tous les partiels
ensemble.

**Partiel par partiel (11.8.0)** : le feutre se pose à environ un cinquième de la corde depuis son extrémité (un peu
différemment sur chaque touche), et un partiel qui a un nœud à cet endroit est à peine freiné - souvent le 4e ou le 5e
sonne encore un instant après le relâchement, tandis que le 2e et le 3e s'éteignent plus vite (d'après le modèle
physique publié avec Resonant Grand, MIT). Les temps d'étouffoir de chaque registre restent ceux mesurés. SAMPLER : sur
la note elle-même (les deux partiels que l'étouffoir épargne le plus) ; HOST : sur les cordes que PianoToLife ajoute.

| Réglage | Ce qu'il fait |
|---|---|
| **Release Level** | Le relâchement de PianoToLife (conseillé : coupez le relâchement dans votre piano et gardez celui-ci). Décochez-le pour garder le relâchement de votre piano, ou mélangez les deux. En mode HOST, la pédale garde ses propres cordes même quand il est décoché (10.5.3) : les notes tenues par une pédale à demi enfoncée s'éteignent naturellement et une pédale enfoncée tard rattrape toujours les notes ; seul le son de relâchement de PianoToLife disparaît (le CPU reste à peu près le même) |
| **Release Decay** | La longueur de la queue de relâchement (plus longue dans le grave) |
| **Release Weights** | La couleur du relâchement (100 % = partiels tels qu'enregistrés) |
| **Ring** | L'énergie qui passe dans les cordes aiguës non étouffées et la gamme duplex |
| **Damper Damping** / **Slope** | La vitesse à laquelle les étouffoirs arrêtent les cordes, plus lente dans le grave, plus rapide dans l'aigu |
| **Felt-Contact** | Le feutre qui touche une corde qui vibre encore, avec son volume et sa couleur |

---

## 10. Clavier, vélocité et moniteur MIDI

### Modes de clavier et vélocité de relâchement

| Mode de clavier | Pour |
|---|---|
| **Standard** (par défaut) | Tous les claviers : chaque relâchement est le relâchement normal calibré |
| **Release Velocity 1-127** | Les claviers qui mesurent la vitesse de relâchement des touches |
| **Kawai VPC1** | Le VPC1, dont la vélocité de relâchement plafonne vers 100 et tombe facilement à 1 |
| **N1X or others** | Les hybrides Yamaha qui envoient la position de la touche par aftertouch pendant qu'elle remonte |
| **Yamaha P-525** | La mesure du relâchement du P-525 |

Dans tous les modes sauf Standard, le relâchement passe par le **Keyboard Note-Off Floor** (1 à 16, 16 par défaut :
la valeur de votre relâchement le plus lent, jamais une note qui ne s'arrête plus) et la **Keyboard Note-Off Curve**,
sur l'échelle interne 0–64 de PianoToLife (64 = un relâchement normal ; depuis un clavier 1-127, 64 et plus = normal).
**Note-Off to Host** choisit ce que reçoit le piano hébergé : **Var** (la même valeur), **64** (toujours normal : pas
de double traitement), **127**, ou **Raw** (ce que le clavier a envoyé). **Disable Aftertouch** / **Disable CC19**
tiennent ces messages à l'écart du **piano hébergé seulement** : le moteur de PianoToLife (touches muettes,
relâchement N1X / P-525) et l'enregistreur MIDI les voient toujours.

### Vélocité

La courbe **VELOCITY** est une ligne de points à glisser (double-clic pour en ajouter ou en retirer un). **CURVE**
écrit rapidement une courbe douce ; **COPY** / **PASTE** l'échangent en texte : `Velocity = [x0, x1, …; y0, y1, …]`
(jouée → envoyée). Depuis la 11.1.2, COPY copie la courbe telle qu'elle joue, **CURVE comprise** (remettez CURVE à 0 après avoir recollé une telle courbe). **CAL** calibre la dynamique de votre piano sur un piano de concert, un piano à queue ou un droit,
d'après le résultat du détecteur de couches. La bande à gauche du graphique montre les vraies couches du piano (orange = jamais
atteinte par cette courbe). Depuis la 10.7.0, une couche trouvée dans les vélocités Silent Key (jamais envoyées)
apparaît en **gris**, n'est plus comptée « not reached », et CAL donne le clavier aux vraies couches seulement.

**SAMPLER (11.4.8)** : CAL est caché - AUTO DYN calibre déjà la dynamique du sampler. **DYN RANGE**, au-dessus de la
courbe, règle de combien v127 est plus fort que v1 sur tout le clavier (dB), depuis la référence d'AUTO DYN
(« 40.3 dB (ref Grand B) ») jusqu'à 0 dB (plat) ; un double-clic ou DEFAULT ramène la référence.

**Grande courbe** (10.8.0) : la petite icône à côté de *sent* ouvre la même courbe dans une grande fenêtre
redimensionnable — plus facile pour les réglages fins. Les deux restent synchronisées ; l'icône (ou la croix de la
fenêtre) la referme.

**Plage du clavier — KEYBOARD** (10.8.0), en bas de la grande courbe : beaucoup de claviers n'envoient jamais 127 (ou
ne descendent jamais très bas) ; le haut d'une courbe — les couches les plus fortes d'une courbe CAL calibrée — est
alors hors d'atteinte. Donnez à PianoToLife les vélocités que votre clavier envoie vraiment : tapez **min** / **max**,
ou cliquez sur **LEARN**, jouez votre note la plus douce et votre plus forte, puis **DONE**. Elles sont étirées sur
toute la courbe, avant CURVE et les points : toutes les couches sont de nouveau atteintes, et la courbe elle-même ne
change pas. Jeu en direct seulement (fichiers MIDI, ANALYSE et AUTO CAL ne sont pas touchés) ; les vélocités Silent Key
sont laissées telles quelles. **FULL** = retour à 1–127 (rien n'est changé), comme le **DEFAULT** de la vélocité et
ALL DEFAULT. C'est un réglage de votre clavier, pas du piano : il est gardé pour cet ordinateur, quel que soit le
preset. Quand la plage n'est pas pleine, la petite courbe affiche *keyboard min-max*.

### Répétition de piano réel (REP)

Sur un vrai piano, deux frappes ne sonnent jamais tout à fait pareil, même à la même vélocité. Un piano échantillonné
rejoue exactement le même enregistrement à chaque frappe — l'effet « mitraillette » des notes répétées rapides. Le
vieux remède des banques d'échantillons est le **round robin** : plusieurs enregistrements de chaque note à chaque
vélocité, joués à tour de rôle — lourd, et rarement complet. **REP** (sous CAL : **Off / Grand D / Grand B / Upright**)
simule plutôt la répétition d'un vrai piano, avec les écarts d'une frappe à l'autre mesurés sur le piano de référence
choisi :

- **SAMPLER** : chaque frappe a ses petites différences de niveau, de brillance et d'extinction, une attaque un peu
  différente dans le grave et le médium, un très léger désaccord dans le grave ; une touche refrappée pendant qu'elle
  sonne encore (pédale enfoncée, répétitions rapides) monte comme sur la référence.
- **HOST** : le piano hébergé fait le son, seule la vélocité varie donc (environ 1, au plus 3 ; jamais hors de sa
  couche de vélocité, jamais sur une touche muette).

Désactivé par défaut ; enregistré dans les presets et les sessions (les anciens s'ouvrent avec REP sur Off) ; coupé
pendant les captures et les mesures. Choisissez la référence la plus proche de votre piano. Pour un piano qui varie
déjà ses frappes (un piano modélisé, ou une banque avec round robins), laissez REP sur Off.

### MIDI CONTROLS (11.5.2)

**MIDI CONTROLS** (à côté de MIDI Monitor) ouvre la liste des réglages que votre contrôleur MIDI peut piloter :
VELOCITY CURVE, DYN RANGE, Resonance Level, VOL, BODY, SYMPATHETIC RESONANCE oui / non, PIANO COMP, REVERB et ECHO
(oui / non et tous leurs boutons), EQ1 / EQ2 oui / non, MIC 1-5 oui / non. **LEARN**, puis tournez un bouton, poussez un
fader ou appuyez sur une touche : son CC (et son canal) est retenu ; **FORGET** l'efface ; pendant l'attente, la fenêtre dit
ce qu'elle reçoit. Un interrupteur est **TOGGLE** (chaque appui le bascule - un pad) ou **LATCH** (allumé tant qu'il est
appuyé ou verrouillé, à partir de 64). Un interrupteur peut aussi apprendre la note d'un pad : depuis l'entrée **PADS /
CONTROLS** (un contrôleur à part, la même entrée que PADS - décochez-le dans les entrées MIDI du piano, dans Options), ou
depuis l'entrée du piano sur un autre canal que les touches (un clavier avec pads : souvent le canal 10 ; jamais le 1).
Les touches, les pédales (CC 64, 66, 67), le Bank Select (CC 0, 32), le CC 88 et les CC 120-127 vont toujours au piano ;
ce qui est appris n'arrive plus au piano ni dans l'enregistrement. Un bouton, une seule fonction : un bouton déjà pris
par le lecteur MIDI (PLAY, REC...), le lecteur média, LIGHTS ou PADS est refusé (la fenêtre dit où), et inversement ;
le bas de la fenêtre liste tout ce qui est appris ailleurs. L'apprentissage est gardé pour
votre contrôleur, quel que soit le preset. Dans un DAW, les réglages bougent tant que la fenêtre de PianoToLife est ouverte.

**PROGRAM CHANGE** (éteint par défaut : les Program Change vont au piano hébergé) : allumé, il change le preset de
PianoToLife - Bank Select (CC 0) **1 = HOST, 2 = SAMPLER, 0 ou rien = le mode affiché** (11.7.0 : les claviers envoient
Bank 0 avant chaque programme), programme 1 = le premier preset de cette liste, 2 = le deuxième... Depuis les entrées
MIDI du piano ou l'entrée PADS / CONTROLS (11.7.0). Un preset SAMPLER charge d'abord ses samples : quelques secondes de
silence.

**MIC 1-5 : MUTE** (11.7.0) : le M de SAMPLER MIX - le micro coupé aussitôt, ses samples restent chargés (MIC n on / off
les décharge et les recharge : une attente à chaque fois).

**PRESET (CC)** (11.7.2) : faites-lui LEARN sur n'importe quel CC - la valeur du CC choisit le preset : **65, 66, 67...** le
1er, 2e, 3e preset de la liste SAMPLER, **63, 62, 61...** le 1er, 2e, 3e de la liste HOST (le mode change si besoin),
**64** rien. Un bouton qui envoie CC 87 = 67 charge toujours le 3e preset SAMPLER ; un potentiomètre charge une fois
immobile (0,3 s). **PRESET + / PRESET -** (11.7.2) : le preset suivant / précédent de la liste, depuis un bouton ou un pad.
Depuis le MIDI (Program Change, PRESET), un preset se charge aussitôt - sans la fenêtre « Load preset? » : les réglages non
enregistrés sont perdus. Sous PROGRAM CHANGE : **le dernier Program Change reçu** (programme, banque, canal, entrée ;
« not taken » si PROGRAM CHANGE est éteint) - le MIDI Monitor ne montre pas ce que MIDI CONTROLS prend.

**11.7.3** : un CC appris marche depuis **les deux entrées** (l'entrée PADS / CONTROLS ou une entrée du piano : le même
geste reçu par les deux compte une fois) ; une note reste liée à son entrée ; les pédales (CC 64, 66, 67) ne s'apprennent
jamais - dans PRESET (CC), 64, 65, 66... sont les **valeurs** du CC. Un preset demandé par MIDI qui demande HOST ou SAMPLER
change d'abord de mode, puis se charge une fois le piano chargé. Sous PROGRAM CHANGE, **Last preset asked** dit ce qui
s'est passé : loaded « ... », la liste a n presets, déjà chargé, en attente du chargement du piano...

**11.7.4** : les presets se chargent enfin depuis le MIDI - PianoToLife prenait chaque Program Change / PRESET pour
« SAMPLER EDIT est ouvert » (il ne l'est que s'il est affiché). Et TAGS > WRITE INTO THE FILE marche sur un .mov : ses tags
QuickTime sont relus et affichés.

**11.7.5** : **IN**, **OUT** et **RESET** de la section de LOOP (CHORDS, MAGIC VIEW) s'apprennent aussi : clic droit dessus.

### Moniteur MIDI

Trois colonnes sur la même ligne : ce qu'envoie votre **clavier** (Keyboard), ce que lit le **moteur** de PianoToLife
(Engine) — la vélocité de relâchement de chaque Note Off (avec le temps de relâchement mesuré sur un N1X ou un
P-525), l'aftertouch et le CC19 — et ce qui part vers le **piano hébergé** (Host). Les différences sont surlignées ; **Export...** enregistre un fichier texte, idéal pour
signaler un clavier qui se comporte à sa façon.

---

## 11. Bruits, corps, salle et sortie

| Partie | Ce qu'elle fait |
|---|---|
| **Key Noise** (GRAND / UPRIGHT) | La mécanique en bois des touches : marteau qui retombe, touche qui arrive en butée, répétition |
| **Pedal Noise** | Chocs de bois, feutres sur les cordes et cordes graves libérées, selon la course et la vitesse de la pédale |
| **BODY** | La taille perçue du piano (à gauche de SOFT) : la fondamentale de chaque note renforcée ou atténuée, en HOST et en SAMPLER. Ce n'est pas un égaliseur : une petite cloche suit **chaque note qui sonne**, sur sa propre fondamentale (touches et pédale suivies). Pourquoi ça aide : sur un vrai piano, la fondamentale est rayonnée par toute la table d'harmonie et se forme avec la distance ; des micros proches captent surtout les partiels aigus et le marteau, et un piano enregistré sonne souvent brillant mais un peu creux. BODY lui rend cette présence, note par note ; et dans un mix le piano se détache sans empâter le grave, puisque seules les notes jouées sont renforcées (un égaliseur remonterait toute la bande). En mode SAMPLER, **AUTO BODY** (10.9.3, EDIT > DRY / DENOISE / BODY) va plus loin : il rend cohérentes les fondamentales des échantillons, couche par couche et touche par touche, écrites dans le -dry ([Manuel du sampler](MANUEL_SAMPLER.md)) |
| **Recorded Room** (appelée Ambience avant la 10.9.3) | Juste sous SYMPATHETIC RESONANCE. **La salle enregistrée dans vos échantillons**, détectée par AUTO CAL et simulée pour tout ce que PianoToLife ajoute (résonance, relâchement, bruits), pour qu'il se fonde dans le piano — jamais autour du son de votre piano, qui la contient déjà. **Ce n'est pas une reverb** : pour placer tout l'instrument dans une salle, utilisez la **REVERB** (ALGO ou IR) ; un piano rendu sec (DRY) n'a plus de salle enregistrée (AUTO CAL décoche alors Recorded Room, 10.9.9). **Room** : Small, Medium, Default, Hall ou **Auto** (10.8.0, voir plus bas). Le curseur va de −6 à +6 dB autour de Default (10.8.0) |
| **Piano Comp**, **Reverb** | Placés après la résonance : tout l'instrument passe dedans |
| **Reverb ALGO \| IR** (10.9.2) | À côté du DEFAULT de REVERB. **ALGO** : le Piano Hall de PianoToLife. **IR** : une reverb à convolution avec une **réponse impulsionnelle** de votre choix (une vraie salle, une plaque, une reverb de légende...). Cliquez sur **IR** : choisissez une IR, **LOAD IR...** (un WAV, AIFF ou FLAC téléchargé : il est copié dans le dossier `Impulse Responses` de votre dossier de sets, et choisi) ou **Open IR folder** (les dossiers qu'il contient, jusqu'à trois niveaux, deviennent des sous-menus). Les IR mono, stéréo et **true stereo** (4 canaux, ou une paire de fichiers « ... L » / « ... R » : choisissez l'un ou l'autre, les deux sont pris) sont lues, à toute fréquence, jusqu'à 10 s ; les fichiers B-format (ambisoniques) ne le sont pas. Le niveau est calé sur le Piano Hall. Choisir une IR met DECAY à la longueur propre de l'IR et DAMP à 0 (l'IR telle qu'enregistrée) ; ensuite **DECAY** raccourcit sa queue et **DAMP** éteint plus vite ses aigus ; MIX, PRE et LEVEL comme d'habitude. Aucune latence. Un preset garde le nom de l'IR : si le fichier manque, le Piano Hall joue et le bouton affiche **IR ?**. DEFAULT = ALGO. IR gratuites : [Voxengo](https://www.voxengo.com/impulses), [OpenAIR](https://www.openair.hosted.york.ac.uk/?page_id=2) (de vraies salles, prenez les fichiers stéréo), [Airwindows](https://airwindows.com/airwindows-impulses) ; les bibliothèques commerciales livrées en WAV marchent aussi |
| **EQ1 / EQ2** (10.4.2) | Cliquez sur **EQ** sous REVERB : les EQ prennent la place de COMP / REVERB (le même bouton les ramène). **EQ1 BEFORE FX** agit avant COMP et REVERB, pour façonner le timbre du piano ; **EQ2 AFTER FX** agit tout à la fin, avant le Ceiling, pour corriger un casque. Pour chacun : **dessinez sur la courbe** (double-clic = un nouveau point, glisser = fréquence et gain, molette sur un point = sa largeur Q, clic droit = le supprimer), PREAMP, RESET = à plat, ou **LOAD** un preset — un `ParametricEQ.txt` d'AutoEq (mesures d'oratory1990, cible Harman) ou un fichier Equalizer APO ; chargez les presets de casque dans EQ2 (désactivez-le pour un bounce ou sur enceintes). Jusqu'à 20 points chacun. Gardé dans le preset et la session. **EQ1 SHOW** (11.1.5, en haut à droite de la courbe) : chaque touche tenue (clavier ou lecteur MIDI) est un trait à la fréquence de sa fondamentale, ses 2e et 3e harmoniques plus pâles, avec son nom et ses Hz — au SR A4 Tuning et dans le tempérament. **EQ1 AUTO** (11.1.5) : le Piano Model chargé comparé au modèle par défaut (Steinway D274) sur les 88 touches, par tiers d'octave ; EQ1 reçoit une bande par zone qui s'écarte (une cloche, ou un shelf à une extrémité), entre 63 Hz et 6 kHz, de -6 dB à +3 dB, avec un préampli négatif pour ne jamais saturer. Il remplace les points de l'EQ1 ; déplacez-les ensuite à la main. Rien ne change dans le Piano Model ni dans les niveaux des touches |
| **ECHO** (11.5.0) | Cliquez **ECHO** à côté d'EQ, sous REVERB : l'écho prend la place de COMP / REVERB (un clic de plus pour revenir ; un point sur ECHO quand il est allumé). **TIME** en ms (FREE) ou sur le tempo - 1/2, 1/4, croche pointée (le son de « Children »), 1/8, triolets de noire et de croche, 1/16 - le tempo de l'hôte dans un DAW, sinon le fichier MIDI qui joue, le morceau qui joue (BPM de CHORDS, avec SPEED) ou celui du métronome ; le temps et le tempo sont affichés. **FEEDBACK** (les répétitions, 0-90 %), **LEVEL** (les répétitions ; le piano lui-même reste), **TONE** (chaque répétition plus sombre), **LOW CUT** (pas de basses dans les répétitions), **PING-PONG** (gauche, droite, gauche...), DEFAULT. Après COMP, avant REVERB ; dans le preset, la session et le BOUNCE |
| **Output Ceiling** | Limiteur de sécurité true peak transparent, avec TRUE PEAK MAX, LUFS et l'indicateur du limiteur (LIM). Depuis la 10.8.1, **CEILING, OUTPUT, VOL et le vumètre** sont réunis sur la ligne du titre DAMPER MECHANICS, dans l'ordre du son. Depuis la 10.9.1 : **un clic sur CEILING pour taper une valeur**, double-clic = défaut |
| **VOL** (10.7.0) | Volume d'écoute, de −40 à +12 dB, juste avant le Ceiling (qui protège toujours). **Un clic pour taper une valeur** (10.9.1), double-clic = 0 dB. **Depuis la 10.9.2, il est sauvegardé avec le preset, l'instrument et la session**, comme le Ceiling (les presets enregistrés avant s'ouvrent à 0 dB) ; ALL DEFAULT le remet à 0 dB. Réglez le vrai niveau de chaque instrument là où il se règle — les micros et LEVEL en mode SAMPLER, le volume du piano hébergé lui-même en mode HOST — et gardez VOL pour le niveau d'écoute |
| **OUTPUT** (10.8.1 ; SWAP L-R depuis la 10.7.0) | **STEREO** tel quel ; **SWAP** gauche et droite inversés (le côté du public au lieu de celui du pianiste) ; **MONO** gauche et droite additionnés (pour les prises coïncidentes ou mono) ; **MONO L** / **MONO R** un seul côté, sur les deux sorties — avec des micros espacés la somme sonne creux (trous de phase), un seul côté non : essayez les deux, gardez le plus plein. Pour une seule enceinte, un retour de scène ou une sono mono. Cela dépend de votre casque / vos enceintes, pas du piano : **charger un preset ou un instrument ne le change jamais**, il revient au redémarrage et avec la session ; ALL DEFAULT le remet sur STEREO |
| **Vumètre** (10.8.1) | Ce qui sort vraiment, après VOL, OUTPUT et le Ceiling : barres L et R, corps = RMS (ce qu'on entend), trait clair = crête, petit repère = la crête la plus haute (1,5 s), rouge au-dessus de −1 dBFS. Repères à −24, −12, −6 et 0 dBFS. Léger pour le CPU |

### AUTO CAL de la Recorded Room : une seule salle pour tout le piano (10.8.0)

Votre piano a été enregistré dans une salle, et cette salle fait partie de son timbre. PianoToLife ajoute des sons que
l'enregistrement ne contient pas : la résonance sympathique, le relâchement, les bruits de touche et de pédale. S'ils
restent secs — ou sonnent dans une autre salle que le piano — l'oreille entend deux espaces superposés : le son paraît
moins naturel, et la salle du piano se brouille.

**AUTO CAL** (à côté de Recorded Room, juste sous SYMPATHETIC RESONANCE) écoute la salle de votre piano **dans son propre son** :
PianoToLife joue quelques notes aiguës tenues et écoute *entre* leurs harmoniques, là où seule la salle sonne. Il en
déduit la durée de la salle et son niveau, puis règle la **Room** sur **Auto**. Tout ce que PianoToLife ajoute sonne
alors dans la même salle que votre piano, et au même niveau. Le son du piano lui-même n'est jamais modifié. Le résultat
s'entend souvent tout de suite : la salle du piano se révèle, au lieu d'être masquée.

- **Lancez-le une fois par piano** (et de nouveau après un changement de micros ou de réverbération dans
  l'instrument). Quelques secondes hors ligne en standalone, environ 25 s dans un DAW ; ne jouez pas pendant la
  mesure. Le bouton reste allumé une fois le piano analysé.
- **Le niveau trouvé s'affiche dans la Room** (par exemple *Auto +3 dB*). Le curseur Recorded Room reste un réglage fin
  autour : baissez-le de quelques points si vous trouvez la salle trop présente — souvent le cas avec des relâchements
  très propres.
- **Un piano très sec** (micros proches ou fermés) : aucune salle n'est trouvée, et depuis la 10.9.9 **Recorded Room est
  décochée** — il n'y a pas de salle à reproduire (recochez-la pour une petite salle, Small, malgré tout). De même pour
  un piano échantillonné dont la salle a été retirée avec **DRY / DENOISE** (SAMPLER) : placez tout le piano dans une
  salle avec la **REVERB** (ALGO ou IR) — voir le [Manuel du sampler](MANUEL_SAMPLER.md). Quand une salle est trouvée,
  Recorded Room est recochée.
- ***The notes did not fully agree*** : les notes mesurées ne s'accordent pas toutes (vieil enregistrement, souffle...) :
  le résultat reste utilisable, vérifiez-le à l'oreille.
- **Après une capture du Piano Model**, PianoToLife propose d'enchaîner les deux AUTO CAL : le niveau de résonance,
  puis la salle.

---

## 12. Presets, lecteur MIDI et affichages

- Les **presets** gardent tous les réglages. En mode SAMPLER (10.6.0), les presets sont les **instruments** (`.ptlset`,
  à côté de leurs échantillons `.wptl`, comme les `.nki` / `.nkx` de Kontakt) : voir le Manuel du sampler.
  Double-cliquez sur un preset ou un instrument (application autonome) ou déposez-le sur la fenêtre.
  **Modifié** (10.7.0) : un **\*** quand un réglage diffère du preset chargé ou sauvé — depuis la 10.9.7 **devant** le
  nom, qui passe en *italique* (jamais coupé). Charger un autre preset, RELOAD, passer de HOST à SAMPLER, déposer un
  preset ou un instrument sur la fenêtre, ou choisir une autre version du piano demande alors d'abord : perdre les
  changements, **Save first** (sauvé sur place, puis on continue) ou Cancel. Chaque mode revient avec son propre
  dernier preset / instrument.
  **Ce qui a changé** (10.9.8) : survolez la boîte PRESET quand le **\*** est affiché : une infobulle liste les
  **dernières modifications** (« Release Level: -2.0 dB → +1.5 dB »…, les 5 dernières, puis « + N other changes »).
  **Clic droit sur la boîte PRESET** : **Undo all modifications** (RELOAD, tout annuler) ou **Undo** la dernière, nommée
  dans le menu.
  **SAVE** (10.7.1) enregistre les réglages actuels par-dessus le preset (l'instrument) affiché, sans fenêtre ;
  **SAVE AS** enregistre sous un nouveau nom (SAVE l'ouvre quand il n'y a pas encore de fichier, par ex. Last Session).
  **Clic droit sur la boîte PRESET** (10.7.1) : **renommer** le preset affiché, ou le **mettre à la Corbeille** (jamais
  effacé définitivement ; pour un instrument, seulement le `.ptlset` et, depuis la 10.9.8, les réglages de ses versions
  ORIG. / DRY n - ses échantillons `.wptl` restent ; la boîte affiche alors **Not saved** tant que le piano joue). **FOLDER**
  ouvre le dossier Presets (HOST) ou le dossier de l'instrument en cours (SAMPLER).
- **Lecteur / enregistreur MIDI** (application autonome) : **LOAD MIDI**, **PLAY**, **REC**, **BOUNCE** (WAV, AIFF, FLAC ou CAF) —
  pour comparer des réglages sur exactement la même interprétation. Après REC, la prise commence à votre première note
  ou pédale (les pédales déjà enfoncées sont gardées) ; recliquez sur REC et la fenêtre d'enregistrement s'ouvre —
  enregistrez un **.mid**, ou (11.0.2) un **.wav / .aiff / .flac** (le .mid est enregistré à côté, puis les options du
  BOUNCE s'ouvrent) ; PLAY joue la prise aussitôt. LOAD MIDI et l'enregistrement ouvrent le même dossier. **ENGINE MIDI REC** (sous
  Disable CC19, activé par défaut) : la prise est écrite telle que le moteur la joue — le relâchement converti dans
  chaque Note Off (64 = normal, en dessous = plus lent), la courbe de vélocité appliquée, tout l'aftertouch gardé
  (compatible Disklavier / N1). Désactivé : l'entrée brute du clavier. Dans PianoToLife, la prise se rejoue en mode
  N1X ou Release Velocity 1-127.
  **Listes de lecture** (10.4.2) : LOAD MIDI ouvre un menu — plusieurs fichiers MIDI d'un coup, un dossier, ou une
  liste **.m3u** ; les morceaux s'enchaînent, **◀ / ▶** passent au précédent / suivant, et le menu permet de lire la
  liste en boucle ou de l'enregistrer en .m3u. Un fichier manquant est sauté. Depuis la 10.7.0, un clic sur la ligne
  MIDI (**2/5 ▾**) ouvre la liste des morceaux : choisissez-en un. Dans le menu de LOAD MIDI, **Ignore volume, pan,
  expression, effects and bank changes in MIDI files** (10.7.1, cochée par défaut) : le lecteur laisse de côté les CC7,
  CC10, CC11, CC91, CC93 et changements de banque des fichiers, si bien qu'un fichier ne peut plus changer le volume de
  votre piano hébergé (Kontakt…) ; ce que vous jouez au clavier n'est jamais filtré. BOUNCE enregistre le morceau chargé, jusqu'à ce que le son s'éteigne (10.5.4 : les notes encore tenues à la fin sonnent jusqu'au bout).
  **Options du BOUNCE** (10.7.0) : après le fichier, une fenêtre règle le **Format** (WAV, AIFF, FLAC — sans perte,
  environ deux fois plus petit — ou CAF), la **Resolution** (16 ou 24 bits, 44,1 kHz) et la **Speed** : **Auto** rend
  hors temps réel, aussi vite que l'ordinateur le peut (SAMPLER : il attend le disque avant chaque bloc, exact à toute
  vitesse ; HOST : le piano hébergé est prévenu qu'il rend hors ligne — s'il ne suit pas, le bounce est refait en temps
  réel) ; **x4 / x2** tiennent cette vitesse ; **x1** = temps réel. La ligne MIDI affiche la vitesse, puis le résultat.
  Le métronome n'est jamais dans le fichier. **Samplerate** (11.4.8) : *44.1 kHz (CD)*, par défaut, ou *as played* (la
  fréquence à laquelle PianoToLife joue - 48 kHz reste 48 kHz, rien n'est converti). La conversion vers 44,1 kHz est
  propre : le convertisseur de Core Audio sur Mac, le sinc fenêtré de PianoToLife sous Windows (rien à installer).
  **BOUNCE ALL** (11.0.2) : avec une playlist, **Pieces : All N pieces of the playlist** bounce tous les morceaux, un
  fichier chacun, dans le dossier choisi, au nom du morceau (jamais écrasé : *nom (2).wav*). La ligne MIDI affiche
  *Bounce all: i/N* ; STOP arrête la série. L'enregistrement du lecteur média n'est jamais dans un BOUNCE ALL. **Clic droit
  sur BOUNCE** (11.1.7) : **Silence before the music**, aucun, 0,5 s ou 1 s, écrit au début du fichier (pour un morceau qui
  commence sur sa première note : certains lecteurs coupent les premières millisecondes).
  **Fréquence d'échantillonnage du standalone** (11.1.7) : PianoToLife retient la fréquence que vous choisissez dans
  Options > Audio/MIDI Settings et y remet la carte au démarrage (il le dit, ou pourquoi il n'a pas pu : un autre
  logiciel tient la carte). Si un autre logiciel ou la carte change la fréquence pendant que vous jouez, PianoToLife suit
  et le dit ; si le système ne le prévient pas, il mesure la fréquence réelle de la carte et propose **RESTART AUDIO**. Le
  VST3 et l'AU suivent le DAW.
  Vous pouvez aussi **déposer des fichiers MIDI sur la fenêtre** (10.6.2) : un fichier, plusieurs (une liste de
  lecture, dans l'ordre de leurs noms) ou un .m3u, comme avec LOAD MIDI. **II (PAUSE)** (10.6.2) : le son s'arrête là
  où il est et la position est gardée ; recliquez pour reprendre de là (avec un piano propre et les pédales du fichier
  à cet endroit). PLAY repart du début.
  **Le lecteur MIDI se souvient** (11.1.1) de son fichier ou de sa playlist et du morceau en cours : ils reviennent au
  démarrage suivant (prêts, sans jouer ; une prise jamais enregistrée n'est pas gardée).
  **11.4.1 — les mesures** dans MAGIC VIEW (MIDI) : une ligne et un numéro à chaque mesure (les temps plus discrets),
  lus dans les changements de tempo et de signature du fichier (4/4 et 120 BPM tant qu'il ne dit rien d'autre ; une prise
  enregistrée dans PianoToLife n'en a pas : « no bars »). En haut : ligne 1 HANDS / VELOCITY / STAFF / ahead ; ligne 2
  **PLAY / PAUSE**, **STOP**, **BAR n : b**, la signature et le tempo à cet endroit, **GO TO** (un numéro de mesure,
  Entrée : la lecture repart au début de cette mesure, les notes relâchées et les pédales comme le fichier les a là ;
  l'audio lié suit), puis le temps et le nom du fichier. La fenêtre principale affiche aussi BAR n : b sur la ligne du
  lecteur MIDI. **BOUNCE avec l'audio du lecteur** (11.4.1) : **End** - à la fin du MIDI (une prise enregistrée : le
  moment de son STOP), l'audio en fondu sur 3 s (par défaut), ou à la fin du fichier audio.
  **VIEW** (11.1.1, à droite de LOAD MIDI, aussi dans la barre compacte) : **MAGIC VIEW (MIDI)** — les notes du fichier
  MIDI joué, ou de la prise qu'on vient d'enregistrer, qui tombent sur un clavier et allument ses touches quand elles
  sonnent, dans leur propre fenêtre (redimensionnable, sa place retenue). **HANDS** : la main gauche en orange, la droite
  en bleu (d'après les deux pistes ou canaux principaux du fichier quand il en a, sinon estimées) ; ou **VELOCITY** :
  les notes colorées selon leur vélocité (vert, jaune, orange, rouge). **ahead − / +** : combien de secondes de notes on
  voit venir. Sous le clavier, les **trois pédales** bougent selon leur enfoncement (demi-pédale comprise) ; les
  touches que vous jouez s'allument en vert.
  **MAGIC VIEW en 11.1.5 : couloirs égaux** — chaque octave coupée en 12 couloirs de même largeur, un par demi-ton :
  chaque note qui tombe a la même largeur, une touche noire est son couloir, et l'avant de do, ré, mi est environ 5 %
  plus étroit que celui de fa, sol, la, si ; un trait sombre sépare si | do et mi | fa.
  **MAGIC VIEW en 11.1.2** : un clavier aux proportions d'un vrai (gardées quand on étire la fenêtre), des notes de la
  largeur d'une touche noire, et **STAFF** : une grande portée au-dessus des notes qui tombent — chaque note à sa hauteur
  en clé de sol ou de fa (selon la main), son temps en largeur (une note longue = un long trait), qui défile vers une
  ligne de lecture rouge, avec l'armure (la tonalité de CHORDS ; pour un fichier MIDI seul, trouvée d'après ses notes)
  et les altérations ; barres de mesure de CHORDS dans la vue Media. Ce n'est pas une partition rythmique : aucune
  valeur de note n'est devinée, elle lit donc aussi une prise libre.
  **Contrôleur MIDI** (11.1.2) : clic droit sur **PLAY, REC, II, ◀ ou ▶** → **LEARN**, puis bougez un bouton, un
  potentiomètre ou une pédale de votre contrôleur : ce CC appuie sur le bouton (valeur de 64 ou plus) et est retiré de
  ce qui est joué. Les pédales (CC 64 / 66 / 67) ne peuvent pas servir. REC arrêté depuis le contrôleur enregistre la
  prise aussitôt sous *P2L-date-heure.mid* dans le dossier de LOAD MIDI, sans fenêtre ; depuis la 11.1.6, la fenêtre
  d'enregistrement d'une prise propose le même nom. Le clic droit sur REC (11.1.6) active aussi **REC and PLAY with the
  audio of the MEDIA player (SYNC)**, le même réglage que dans la fenêtre MEDIA.
  **Recent** (11.1.2) : LOAD MIDI et le LOAD... du lecteur média listent les 5 derniers morceaux joués et, depuis la 11.9.7, les 5
  dernières **listes de lecture** ouvertes (un .m3u ou un dossier). En bas des deux menus, **Clear the recent files and playlists**
  vide ces listes ; aucun fichier n'est touché. **Clear the playlist (unload)** retire le morceau ou la liste du lecteur : rien ne
  revient au démarrage suivant.
  **METRO** (10.4.2) : clic = métronome marche / arrêt (le bouton affiche le tempo) ; clic droit = tempo (30–360 BPM,
  TAP), mesure (aucune, 1/1, 2/2, 2/4, 3/4, 4/4, 5/4, 8/4, 3/8, 6/8, 7/8, 8/8, 9/8, 12/8 — premier temps accentué, les groupes plus légèrement), son (bois ou bip), volume et **décompte**. On l'entend seulement — jamais
  dans un bounce ni dans la prise MIDI. Métronome en marche, REC démarre sur une mesure (après une mesure de décompte
  si coché) et le tempo et la mesure sont écrits dans le fichier MIDI : la prise tombe sur la grille d'un DAW.
- **Lecteur MEDIA** (11.0.0, standalone) : le bouton **MEDIA**, à gauche de LOAD MIDI (aussi dans la barre compacte),
  ouvre un lecteur dans sa propre fenêtre, déplaçable (MEDIA la referme ; la musique continue). Il joue un
  enregistrement ou une vidéo **avec vous** : il est seulement entendu et ne passe jamais dans le traitement du piano.
  - **LOAD...** : un ou plusieurs fichiers, un dossier ou une playlist **.m3u** (et enregistrer la playlist). WAV,
    AIFF, FLAC, Ogg, MP3, M4A et **vidéos MP4, M4V, MOV** (aussi WMV et AVI sous Windows ; le son d'une vidéo est lu une
    fois, puis gardé). Un clic sur le nom liste les morceaux ; **◀ PLAY STOP ▶ LOOP**, la position et VOL. La dernière
    playlist et le dernier morceau reviennent au démarrage suivant (sans jouer).
  - **LEVEL** : chaque fichier au même niveau sonore — **-14 / -16 LUFS** (streaming), **-23 LUFS** (radio-télé) ou Off
    (tel qu'enregistré) — avec un seul gain qui ne le fait jamais dépasser -1 dBTP. **CEIL.** (-1 / -2 / -3 dB) : le
    limiteur true peak propre au média, comme le Ceiling du piano. Pendant la lecture, piano et média ensemble restent
    sous -0,3 dBFS.
  - **Play at A4 =** (432–448 Hz) : le La de chaque fichier est mesuré (« Recorded at A4 = 438.6 Hz ») et le fichier
    est joué au La choisi, juste avec votre piano. Le tempo bouge d'autant (20 cents = 1,2 %).
  - **REC and PLAY with the MIDI (and BOUNCE)** (♫ sur la ligne MIDI) : REC fait un décompte (chiffres orange, sur une
    mesure avec METRO), puis la prise MIDI et l'enregistrement démarrent ensemble ; le nom, la position et le diapason
    de l'enregistrement sont écrits dans le fichier MIDI. PLAY d'une telle prise demande (11.1.1) **With the audio** (les deux synchronisés — PAUSE et STOP aussi, LOOP répète les deux) ou **MIDI only** ; un fichier MIDI enregistré sans l'audio ne lance jamais le lecteur média. **BOUNCE** peut mettre l'enregistrement dans le fichier audio avec votre piano (option « Audio
    file: in the bounce »).
  - **VIDEO** (SCREEN avant la 11.3.6) : une fenêtre pour un deuxième écran, redimensionnable, plein écran par double-clic (sa place et sa
    taille sont retenues). Elle montre la **vidéo** en synchro avec le lecteur et les **paroles** d'un fichier **.lrc**
    du même nom à côté du fichier audio ou vidéo (ligne en cours en gras, les suivantes dessous). Bougez la souris : une
    barre pour la **couleur** des paroles, l'opacité du **texte**, un **bandeau** transparent derrière elles (sur une
    vidéo), la **taille** et le plein écran.
  - **CHORDS** : les accords du morceau joué, trouvés par analyse (quelques secondes, une fois par fichier) : l'accord
    en cours en grand, la **tonalité** et le **diapason** de l'enregistrement, et les accords qui **défilent** sur les
    temps du morceau (mesures marquées), la tête de lecture en blanc. **colour** et **zoom − / +** ; la fenêtre est
    redimensionnable. **AUTO | BEATS | FREE** (11.0.1) : **BEATS** place les accords sur les temps trouvés d'après les
    attaques (stable) ; **FREE** suit l'harmonie seule, sans grille (piano libre, rubato) ; **AUTO** garde
    BEATS et ajoute les accords de passage que FREE entend entre les temps. Chaque mode est analysé une fois, puis on
    bascule instantanément. **BEATS** est le mode par défaut depuis la 11.1.0 (le plus stable) ; votre choix est retenu.
  - **CHORDS LIVE** (11.6.0, clic droit sur CHORDS) : les accords d'une **entrée audio** ou d'un **micro** (INPUT et son
    canal : 1, 2, 1 + 2...), ou du **son d'une application** (INPUT : « APP: ... » - macOS 14.2 ou plus, Windows 10 version
    2004 ou plus ; les processus d'aide du navigateur sont écoutés avec lui), au fur et à mesure qu'ils sont joués. **ON** :
    le niveau, l'accord en cours en grand et son **degré** dans la tonalité (I, ii, IV, V7, vi, bVII... ; minuscules :
    mineur, o : diminué), la **tonalité** (chaque analyse vote, les plus récentes pèsent plus : elle ne change que sur une
    vraie modulation), le **La entendu** (« ~ » tant que c'est une estimation) et les **gammes pour improviser**. Tous les
    accords depuis ON en **grille** (la molette remonte ; en bas, elle suit de nouveau) ; une suite de 2 à 8 accords qui
    **revient** prend la même couleur, « x2 », « x3 » à son début ; la ligne du bas compte les accords du morceau.
    **CLEAR** : tout est oublié (un nouveau morceau). Les 6 dernières secondes sont analysées 4 fois par seconde ; un accord
    s'affiche quand deux analyses sont d'accord - environ 0,6 à 0,8 s après avoir été joué. L'entrée est **seulement
    écoutée** (son propre appareil, en entrée seule) : jamais rejouée, enregistrée ni mise dans BOUNCE. Fermer la fenêtre
    ferme l'entrée. LIGHTS (SEND CHORDS / BOTH) envoie 48 + sa fondamentale à chaque changement quand le lecteur média ne
    joue pas. macOS demande une fois l'accès au micro, ou à « l'enregistrement audio du système » (APP : Réglages Système >
    Confidentialité et sécurité > Enregistrement de l'écran et de l'audio du système).
  - **PIANO ONLY** (11.7.0, à gauche de NO VOICE) : les accords lus sur le **stem du piano seul** (un duo piano et voix,
    un live avec des applaudissements, d'autres instruments qui brouillent l'harmonie) ; NO VOICE ou PIANO ONLY, le choix
    est gardé. Depuis la 11.7.0, CHORDS et MAGIC VIEW utilisent les stems dès qu'ils sont prêts - sur le disque ou en
    mémoire - quoi que joue le lecteur.
  - **TEMPO** (11.7.5, à gauche de PIANO ONLY) : quand les temps suivent les croches (un morceau lent lu deux fois trop
    vite) ou un morceau ternaire, choisir **/2**, **x2**, **x2/3** ou **x3/2** : les temps sont retrouvés à ce tempo et les
    accords lus dessus ; MAGIC VIEW, EXPORT et LIGHTS suivent. **As found** : le tempo trouvé par PianoToLife. Gardé pour
    le morceau.
  - **b / #** (11.7.5, à gauche de TEMPO ; le même bouton dans MAGIC VIEW, synchronisé) : **b** tous les noms en bémols,
    **#** tous en dièses, éteint (AUTO) dans le sens de la tonalité - la tonalité et tous les accords toujours dans le même
    sens : CHORDS et la partition sont d'accord ; une tonalité sans armure dans ce sens (Dbm en bémols, G# en dièses)
    s'écrit dans l'autre (C#m, Ab). La tonalité affichée, l'armure de la partition et
    l'EXPORT suivent. Gardé pour le morceau.
  - **IN / OUT / RESET / LOOP** (11.7.5, à droite de la ligne des chanteurs ; les mêmes dans MAGIC VIEW) : **IN** et
    **OUT** à l'instant entendu, sur le temps le plus proche ; leurs repères (bleus) se glissent à la souris n'importe où
    (sans temps) ; **RESET** les efface ; **LOOP** est le LOOP du lecteur : allumé avec IN et OUT posés, la section
    boucle (fondu de 5 ms à la sortie et à l'entrée ; allumé après OUT, retour à IN tout de suite) ; allumé sans eux, le
    morceau boucle comme avant. Clic droit sur IN, OUT, RESET ou LOOP : appris par un pad ou un contrôleur MIDI. Pas
    gardée : un autre morceau l'efface.
  - **Les temps** (11.7.5) : trouvés aussi avec les notes graves (grosse caisse, basse) - la grille ne tombe plus sur les
    contretemps - et le tempo suivi quand il bouge (live, rubato), d'un temps au suivant dans un cadre (jamais doublé
    sur une montée).
  - **Vérifié au piano** (11.8.0) : après les accords lus dans le son, les notes du piano sont lues en arrière-plan
    (« checking with the piano... », puis « piano check: N under the chords ») ; les accords diminués que le son cache (un
    dim7 sous les harmoniques de la basse, des dim / dim7 / m7b5 arpégés ou en basse d'Alberti) s'affichent sous l'accord
    en orange dans CHORDS, MAGIC VIEW et la vue clavier (pas dans les exports). **BEST** (à gauche de b / #, mémorisé) :
    un seul nom, celui du piano là où il en a trouvé un (CHORDS, partitions, exports). Aussi en 11.8.0 : la tonalité
    n'est plus prise pour sa dominante, les accords diminués ne sont plus en retard d'un temps, le temps du morceau
    (1:20 / 4:50) à côté de la tonalité / l'accordage / le tempo.
  - **tempo** (11.7.6, à côté de la tonalité et de l'accordage) : le tempo du morceau là où il joue (nos temps autour de
    la tête de lecture, la médiane de 8).
  - **colour - les motifs** (11.7.6) : une série de 3 à 8 accords entendue de nouveau (sans la basse) prend une couleur
    douce - une teinte et un trait sous ses accords - à chaque fois qu'elle revient ; la série qui couvre le plus
    d'accords d'abord.
  - **GRID** (11.7.6, à gauche de colour) : tout le morceau **mesure par mesure** en grille d'accords, 4 mesures par
    ligne : chaque accord là où il commence dans sa mesure, **%** pour une mesure qui continue, les couleurs des motifs,
    la mesure jouée encadrée et gardée en vue. Un clic sur une mesure : le lecteur y va ; la molette fait défiler. Elle
    se ferme avec CHORDS.
  - **Accords sus** (11.7.6) : un accord dont la tierce manque vraiment, sur une basse qui ne se pose pas (une basse qui
    descend), est lu sus quand un seul accord sus explique les notes (C#m -> G#sus4).
  - **CHORDS LIVE - motifs et NEXT ?** (11.7.6) : les séries répétées de la grille prennent les couleurs des motifs de
    CHORDS ; **NEXT ?** devine l'accord suivant - les 4, 3 ou 2 derniers accords entendus l'ont déjà été : ce qui les
    suivait alors, dans la couleur de la série (« as before »). Le NEXT de LISTEN DELAY, s'il est allumé, passe d'abord.
  - **CHORDS LIVE - LISTEN DELAY** (11.7.0, de 0 à 10 s par 0,25 s) : si ce que vous écoutez est retardé volontairement
    (un câble virtuel avec un délai), choisissez le même délai : le cadre blanc est l'accord entendu, le suivant entouré
    d'orange. Le **La entendu** (mesuré sur 20 s) sert désormais d'accordage à l'analyse.
  - **CHORDS NO VOICE** (11.6.0, à côté de AUTO | BEATS | FREE, éteint par défaut) : quand les stems du morceau existent
    déjà, les accords de piano + le reste, sans la voix (une note chantée n'est plus prise pour celle de l'accord) ; la
    ligne d'info dit « without the voice (stems) ». Sans stems : le mix (« no stems yet ») ; jamais de séparation lancée
    pour cela ; stems prêts plus tard : analysé de nouveau.
  - **Scratch** (11.6.0) : tenez la bande des accords et tirez - le morceau suit la souris (le temps exact à côté de la
    ligne blanche) et son son se joue comme un vinyle : lent, rapide (jusqu'à 4 x), à l'envers, silencieux à l'arrêt.
    Relâché, le lecteur est là (il repart s'il jouait). Un clic sur un accord : le lecteur à son début. Seulement entendu.
  - **Le nom des accords** (11.6.0) : dièses ou bémols selon la tonalité (F#m en La, Bb en Fa ; mi bémol mineur, pas ré
    dièse mineur), la fondamentale selon son degré (Bb en Sol, G# en la mineur), la basse comme note de l'accord (E/G#,
    D/F#) ; jamais Cb, Fb, E#, B#. Depuis la 11.7.5, tout le morceau dans le même sens (b / #) ; après TRANSPOSE, selon la nouvelle. Une
    dominante dont la tierce majeure s'entend est lue majeure (C# avant F#m), et le V d'un II-V-I même sans tierce
    entendue (Cm - F - Bbm).
  - **NO VOICE / NO PIANO / CLEAN** (11.1.0, dans la fenêtre CHORDS) : la **voix** et / ou les **pianos** (acoustique
    et numérique) retirés du morceau joué, pour jouer ou chanter à leur place ; tout le reste est l'enregistrement
    lui-même. Le morceau est **séparé une seule fois**, en arrière-plan, avant de jouer (une barre de progression,
    **CANCEL** ; environ la moitié de la durée du morceau sur un Mac Apple Silicon), et gardé dans le dossier **Stems** de
    votre dossier de samples : la fois suivante, c'est instantané. Les boutons basculent ensuite aussitôt, pendant la
    lecture ; le TUNING s'y applique, et un BOUNCE avec le média reprend ce que vous entendez. **CLEAN** (avec NO PIANO) :
    là où le piano joue presque seul (une intro), ses derniers restes sont retirés aussi. Rien n'est exporté. Depuis la
    11.2.4, chaque nouveau morceau (et chaque démarrage) commence avec NO VOICE et NO PIANO éteints : rien n'est
    séparé sans un clic (CLEAN garde son choix). Si une séparation échoue, ce qu'a dit le moteur
    est dans **Stems/last-separation-error.txt**. Plus la source est propre, plus les stems le sont (11.7.6) : un FLAC, un WAV ou un MP3 à haut débit se sépare bien mieux que le son compressé d'une vidéo. Fonctionne au mieux sur un Mac Apple Silicon ou un PC avec une carte
    NVIDIA RTX (Windows : la carte graphique via Vulkan, sinon le processeur, bien plus lent) ; sur des ordinateurs plus
    anciens, cela peut être très lent et n'est pas garanti. **CREDITS** : le modèle « MVSep Mega 53 Stems » de ZFTurbo et
    le moteur BSRoformer.cpp (tous deux sous licence MIT) ; les textes des licences sont installés avec PianoToLife.
  - **MUTE / SOLO** (11.7.0, dans le lecteur, sous REC and PLAY) : deux rangées pour **BASS**, **DRUMS** (11.7.6), **PIANO**,
    **VOICE** et **OTHER** (OTHER = tout le reste : guitares, cordes, synthés...). **MUTE** retire une partie ; **SOLO** la garde seule -
    plusieurs SOLO s'entendent ensemble, et tant qu'un SOLO est allumé la rangée MUTE ne compte pas. Tout allumé =
    l'enregistrement, à l'échantillon près. Le premier clic sur un morceau pas encore séparé le sépare (comme avant).
    **CLEAN PIANO** (avec PIANO coupé) et les boutons des chanteurs (sous le MUTE de VOICE, clic droit : CUT / BACK)
    marchent comme avant. Les stems séparés avant la 11.7 n'ont pas de basse : **BASS** est grisé (OTHER la contient
    alors) - RESET STEMS sépare de nouveau le morceau, avec la basse. MAGIC VIEW est à droite de la rangée MUTE. Clic droit
    sur un bouton : un pad MIDI (MUTE / SOLO BASS, PIANO, VOICE, OTHER). Éteints à chaque nouveau morceau.
  - **DRUMS** (11.7.6, dans MUTE / SOLO entre BASS et PIANO) : la batterie **et les percussions** (shakers,
    tambourins, triangles) - MUTE DRUMS pour jouer avec, SOLO DRUMS pour entendre le groove seul. Séparées par les têtes
    batterie et percussions du modèle ; les stems séparés avant la 11.7.6 n'en ont pas (**DRUMS** grisé : RESET STEMS).
    Corrigé aussi en 11.7.6 : la basse était doublée dans les stems (deux têtes du modèle donnant la même basse) - BASS
    était trop fort et SOLO OTHER contenait une basse inversée ; les morceaux déjà séparés sont corrigés sans nouvelle
    séparation. Le haut des cymbales n'est pas toujours pris en entier : ce qui reste s'entend dans OTHER.
  - **KEEP BACKING** (11.9.7, à droite de la ligne des chanteurs ; aussi dans le menu du clic droit sur MUTE VOICE ; éteint par
    défaut, votre choix est retenu) : avec MUTE VOICE ou les boutons des chanteurs, le chanteur principal part et les **chœurs
    restent**. PianoToLife les trouve à gauche et à droite de l'image stéréo, le chanteur étant au milieu : rien n'est séparé de
    nouveau, et les morceaux déjà séparés en profitent tout de suite. Cela dépend du mixage : aucun effet sur un enregistrement
    mono ; des chœurs placés au milieu partent avec le chanteur ; un chanteur doublé à gauche et à droite reste en partie ; un
    peu de la réverbération ou des « s » du chanteur peut s'entendre.
  - **Aussi dans le lecteur** (11.1.1) : **NO VOICE / NO PIANO / CLEAN** sous REC and PLAY, avec la progression et
    **CANCEL** — les mêmes interrupteurs que dans CHORDS.
  - **FAST / QUALITY** (11.1.4, dans le lecteur et dans CHORDS) : **QUALITY** = la meilleure séparation (11.8.2 : sur la
    carte graphique du Mac, environ 19 s par minute de musique sur un M2 Pro - la toute première séparation 1 à 2 minutes
    de plus, une seule fois ; environ 1,6 fois plus vite avec une NVIDIA RTX récente), **FAST** = un peu moins propre
    (Windows : environ deux fois plus rapide ; sur Mac depuis la 11.8.2, le même temps que QUALITY). Chacune est
    gardée à part dans le dossier Stems ; la meilleure déjà séparée est jouée (FAST choisi et QUALITY présente : QUALITY
    joue, rien n'est séparé à nouveau). QUALITY choisie avec seulement FAST présente : FAST joue pendant que QUALITY se
    sépare. Le choix est retenu.
  - **CLEAN PIANO** (11.1.4, anciennement CLEAN ; 11.8.0 : allumé, à 100 %, à chaque démarrage) avec son **curseur de force** à côté : 0 % = pas de nettoyage, 100 % =
    comme séparé, jusqu'à 200 % = plus profond (les restes du piano retirés aussi là où il domine moins ; peut amincir
    les instruments qui jouent les mêmes notes). Une nouvelle force est calculée une fois à partir des pistes séparées
    (quelques secondes ; la ligne d'état l'indique). Double-clic : 100 %.
  - **MAGIC VIEW : la partition gravée** (11.9.8). **PIANO**, **VOICE**, **OTHER**, **BASS** avec STAFF, et les vues **ALL**, sont dessinés comme
    une partition imprimée, sur des mesures trouvées en écoutant l'enregistrement. Ce qui suit sur la portée en figures (11.7.2) vaut
    toujours pour EXPORT, qui garde son écriture.
    - **Le bouton de mesure** (à droite de STAFF) ouvre un menu : **AUTO**, 4/4, 3/4, 2/4, 2/2, 6/4, 3/8, 6/8, 9/8, 12/8, ou **No bars** : chaque
      note à son instant, sans mesures ni valeurs. Gardé pour chaque morceau. AUTO écrit toujours des mesures ; il peut se tromper, surtout
      dans un mouvement lent (un 6/8 entendu à 3/4) : choisissez la mesure dans le menu. Pas de 5/4 ni de 7/8. EXPORT et la grille de
      CHORDS ne connaissent que 4/4, 3/4 et 6/8.
    - Pendant la recherche des mesures (« listening for the bars... »), PIANO et les vues ALL montrent les notes comme elles sont jouées.
    - Triolets, sextolets et triples croches sont choisis temps par temps et main par main. Une ou deux notes très courtes juste avant une
      autre, à un ou deux demi-tons, sont écrites en **petites notes** (piano) ; une appoggiature lente est écrite comme une note ordinaire.
    - ALL et ALL 2 : une portée par partie, sur les mêmes mesures. ALL 3 et ALL 4 : une double portée, une couleur par partie. Une voix grave
      ou une basse très grave est écrite plus haut, « (8vb) » ou « (15mb) » à côté de son nom. Une même note lue dans PIANO, OTHER et BASS
      n'est écrite qu'une fois.
    - Les portées comme avant : clic droit sur IMPROVE WITH SCORE, puis décochez **The staves engraved, written from the notes read**.
  - **Se déplacer dans le morceau** (11.9.8, MAGIC VIEW et VIEW du lecteur MIDI) : la barre à droite du temps ; cliquez ou faites glisser. Les
    notes et la partition suivent la souris, le lecteur y va quand vous lâchez. Absente si la fenêtre est étroite.
  - **Ce qui a été lu est gardé** (11.9.8) : les accords, les notes, l'accord de l'enregistrement et les mesures d'un morceau sont gardés dans
    Samples/Stems/_readings (600 Mo au plus, les moins utilisés partent d'abord) et sont là tout de suite au démarrage suivant. Le dossier
    peut être supprimé : tout est alors relu. **Read the piece again (notes and bars)**, dans le menu du clic droit sur IMPROVE WITH SCORE,
    relit ce morceau à neuf ; les stems, les paroles et vos réglages restent.
  - **Avec ou sans les stems** (11.9.8) : MAGIC VIEW cherche les stems du morceau à son ouverture et à PLAY, PAUSE et STOP. Une séparation qui
    finit pendant qu'il est ouvert est prise au PLAY ou au STOP suivant.
  - **MAGIC VIEW : la partition** (11.7.2). **STAFF** et **ALL** écrivent les notes en **figures** - noires, croches,
    doubles croches, triolets, points, liaisons par-dessus les barres, ligatures, silences - sur les temps de CHORDS
    (chaque temps découpé en doubles croches ou en triolets, selon les notes). Les **accords** sont écrits au-dessus de la
    portée (et à gauche des notes qui tombent) ; chaque mesure a son **numéro** (1 = la première mesure complète ; une
    levée n'en a pas). **Métrique** (à droite de STAFF) : **AUTO / 4/4 / 3/4 / 6/8**, gardée pour chaque morceau - AUTO
    ne dit 3/4 que si la basse le marque nettement (une valse sans basse marquée, un piano seul, un orchestre : choisissez
    3/4). Les mesures sont placées sur tout le morceau : là où les accords changent longtemps un ou deux temps à côté,
    les barres suivent (une mesure de 2, 3 ou 5 temps). **PIANO** et **OTHER** sont lus par Basic Pitch (comme VOICE et
    BASS) ; OTHER sans les coups de batterie (11.7.6 : avec un stem DRUMS, sans la batterie elle-même). **SENS** (0 à 100 %) est gardé pour chaque partie - depuis la 11.7.5
    PIANO, OTHER et BASS 50 %, VOICE 100 % par défaut. Dans **ALL**, le stem de basse
    a sa propre portée sous OTHER.
  - **Les réglages de lecture de chaque partie** (11.7.3) : clic droit sur PIANO, VOICE, OTHER ou BASS (ou clic sur
    « sens. », souligné : la partie que SENS affiche). **VOICE** et **BASS** - **MIN NOTE** (une note plus courte est
    écartée ; 60 ms pour la voix, 80 pour la basse), **SMOOTH** (le vibrato moyenné ; plus court garde les ornements et
    les notes répétées : 150 / 80 ms) et **DETECTION** (à quel point la lecture doit être sûre d'entendre la partie :
    0,15 pour la voix, 0,30 pour la basse) - la partie est relue une fois le curseur lâché (quelques secondes).
    **PIANO** et **OTHER** - **MIN NOTE** (128 ms), **JOIN** (une touche coupée en deux dans ce délai, sans nouvelle
    attaque, fait une seule note : 150 ms), **ATTACK** et **HOLD** (ajoutés aux seuils de SENS : plus bas = plus
    d'attaques / notes tenues plus longtemps) - aussitôt. Plus bas garde plus de notes, et quelques parasites. Chaque
    partie garde les siens ; double-clic sur un curseur : sa valeur par défaut (la lecture d'avant). Ils valent pour
    STAFF, ALL, ALL 2 et EXPORT.
  - **Les notes, 11.8.2** : **OTHER** est aussi lu par le modèle de piano (ses notes ajoutées là où la lecture
    habituelle n'en a pas : lignes rapides de cordes, accompagnements rythmés) et **BASS** par le modèle de piano seul,
    une note à la fois (SENS : la force d'attaque demandée ; les notes répétées gardées séparées) ; les notes du modèle
    gardées avec les stems (`<stem>-notes.txt`, relues après une nouvelle séparation ou une nouvelle version de la
    lecture). Les parties sont lues d'avance en arrière-plan dès qu'un morceau avec ses stems est dans le lecteur.
    Pendant la lecture d'une partie : « Reading the notes: OTHER (4/4) 45 % » et une barre. La partition : 8va / 8vb
    sur les portées de PIANO et d'OTHER ; les portées d'OTHER partagées au do central ; une note de piano qui demanderait
    deux lignes supplémentaires ou plus vers l'autre portée s'écrit sur celle-ci (dans la couleur de sa main) ; hampes et
    ligatures jamais tournées vers l'espace entre deux portées. VOICE : un seul nom pour une hauteur tenue, une note entre
    deux touches suit la tonalité des accords autour.
  - **Les notes, 11.8.0** : **PIANO** est lu par un modèle de transcription du piano (Q. Kong et al., CC BY 4.0) -
    sur le GPU du Mac ; sur Windows sur une carte graphique dédiée (RTX, Radeon), sinon le processeur ; lu une fois et
    gardé avec les stems (piano-notes.txt), relu après une nouvelle séparation. **VOICE** par un modèle de transcription
    du chant (S. Yong, L. Su, J. Nam, MIT) - où chaque note commence et finit - sa hauteur mesurée sur la voix (DETECTION
    règle toujours la sûreté de cette ligne ; MIN NOTE et SMOOTH sont ceux de la lecture habituelle, utilisée quand le
    modèle ne peut pas tourner) ; gardé dans voice-notes.txt. Sans les modèles (ou s'ils échouent), PIANO et VOICE lisent
    comme avant. **OTHER** est lu à la force de CLEAN PIANO choisie. La partition : des croches plutôt que des doubles
    croches liées par-dessus le temps ; l'armure est toujours la tonalité de CHORDS ; dans les vues ALL chaque portée a
    la place de sa note la plus haute et la plus basse (aucune note coupée au bord). MEDIA : IN, OUT, RESET, LOOP, le
    temps et l'état sur une deuxième ligne. Les réglages de lecture repartent de leurs valeurs par défaut à chaque
    démarrage (PIANO 15 %, VOICE 100 %, OTHER et BASS 50 %).
  - **Les notes, 11.7.6** - mesurées sur des partitions de référence : **VOICE** commence chaque note sur sa propre
    attaque (elle était trouvée ~70 ms en retard), sépare une syllabe chantée de nouveau sur la même hauteur, et mesure la
    hauteur le long de la note (les notes tenues étaient lues un demi-ton trop bas) : mélodies chantées 23 % -> 91 %.
    **PIANO** a ses propres valeurs par défaut (MIN NOTE 60 ms, JOIN 0 : les accords répétés gardés, HOLD -0,05) et
    écarte les « fantômes » d'octave (une note 12, 19 ou 24 touches au-dessus d'une autre, attaquée avec elle, bien plus
    douce) : 61 % -> 72 %. **BASS** : ses notes 50 ms plus tôt (elles arrivaient en retard), SMOOTH 40 ms : 42 % -> 70 %.
    **OTHER** a ses propres valeurs par défaut (MIN NOTE 58 ms, ATTACK -0,15, JOIN seulement sur une reprise douce) et
    trouve les attaques lentes d'une nappe ; avec un stem DRUMS il est lu sans la batterie : 38 % -> 69 % sur un
    arrangement de test. Les réglages restés aux anciennes valeurs par défaut passent aux nouvelles ; les vôtres sont
    gardés (double-clic sur un curseur : sa valeur par défaut).
  - **L'armure** (11.7.6) : la tonalité de CHORDS, sauf si une autre tonalité demande au moins 3 points d'altérations en
    moins sur les notes affichées (toutes les parties dans les vues ALL) - les bonnes notes ne s'écrivent plus chacune
    avec un bécarre. EXPORT de même.
  - **Quatre vues ALL** (11.7.6) : STAFF -> **ALL** (VOICE, PIANO, OTHER, BASS) -> **ALL 2** (sans OTHER ; sa basse
    gardée sur la portée BASS quand il n'y a pas de stem de basse) -> **ALL 3** (VOICE, PIANO, BASS sur une double
    portée) -> **ALL 4** (toutes les parties sur une double portée) -> arrêt. EXPORT suit la vue (ALL 2, ALL 3 : pas de
    piste OTHER).
  - **ALL 4** (11.7.3, appelée ALL 2 jusqu'à la 11.7.6) : toutes les parties sur une seule double portée, chacune dans
    sa couleur - en haut : la voix, la main droite du piano, les notes aiguës d'OTHER ; en bas : la basse, la main gauche,
    les notes graves d'OTHER (les notes qui commencent ensemble sur une portée forment un accord). EXPORT depuis ALL 4 :
    une partie sur deux portées (le MIDI garde une piste par partie). Quand la tonalité est trouvée à partir des notes
    (un fichier MIDI), mi bémol mineur s'écrit en bémols, comme dans CHORDS.
  - **NAMES** (11.9.7, à droite d'EXPORT quand STAFF ou ALL est affiché ; aussi dans le VIEW du lecteur MIDI, deuxième ligne) : le nom
    des notes loin de la portée (C, D, E...), à partir de la deuxième ligne supplémentaire, comme dans SCORE. Les portées sont un
    peu plus petites pour faire la place ; le PDF d'EXPORT a les noms aussi. Pas sur la partition gravée (IMPROVE WITH SCORE).
  - **VOICE avec beaucoup de réverbération** (11.9.7) : quand la voix continue de résonner après ses phrases (une salle, une église,
    un enregistrement ancien), PianoToLife la lit une deuxième fois avec son écho atténué, pour trouver où commencent les notes ;
    leur hauteur est toujours mesurée sur la voix elle-même. Plus de notes justes, et quelques notes en trop de plus. La première
    lecture d'un tel morceau est environ deux fois plus longue. Chaque morceau déjà lu est relu une fois.
  - **EXPORT** (11.7.2, à droite de PLAY ; « ANALYSING... » tant que CHORDS et les notes de la vue ne sont pas prêts) : la
    fenêtre Enregistrer du système - le nom du dossier (celui du morceau par défaut) et l'endroit ; dedans, au nom du
    dossier : **.pdf** (les portées de la vue sur fond blanc, A4, 4 mesures par ligne, prêt à imprimer - dessiné par
    PianoToLife, aucun autre logiciel), **.musicxml** (pour un logiciel de partition : notes, silences, liaisons,
    triolets, tonalité, métrique et ses changements, tempo, accords) et **.mid** (une piste par partie ou main, chaque
    temps de CHORDS un temps du fichier - il joue en mesure avec l'enregistrement - les accords en marqueurs). STAFF
    exporte sa partie, ALL toutes les parties affichées (VOICE, PIANO, OTHER, BASS). Jusqu'à la fin de la musique (le
    dernier accord, des mesures de silences après la dernière note). Un export de ce nom déjà là : « Overwrite it? ».
  - **MAGIC VIEW : VOICE et BASS** (11.7.0) : **PIANO · VOICE · BASS · OTHER**. **VOICE** est relue par un modèle de
    lecture de notes (Basic Pitch, Spotify, Apache 2.0) : où la voix chante et quelle note, la hauteur de chaque note
    mesurée sur sa partie stable (beaucoup moins de notes dues au vibrato, aux glissés, aux respirations). **BASS** (stems
    avec la basse, 11.7.0) lit le stem de basse de la même façon, réglée pour une basse (notes dès 80 ms, octave vérifiée)
    ; en ambre sur le clavier ; sur la portée elle est écrite une octave plus haut (deux pour une basse très grave), « 8 »
    (« 15 ») sous la clé de fa, comme les partitions de basse - le clavier et les notes qui tombent gardent la vraie
    hauteur. Dans **ALL**, la portée de basse vient du stem de basse quand il existe.
  - **MAGIC VIEW** (11.1.1, dans le lecteur, une fois le morceau séparé) : les notes de son **PIANO**, de sa **VOIX**
    (une note à la fois ; 11.4.4 : la ligne chantée lue comme une hauteur - plus d'harmoniques, de souffles ni
    d'instruments restés dans la piste ; sens. règle la phrase la plus faible affichée) ou de ses **autres** instruments (**OTHER**, la basse en orange), lues sur les pistes séparées
    et qui tombent sur un clavier en rythme avec la musique (pauses, sauts, TUNING). C'est une lecture du son, pas une
    transcription : **sens. − / +** montre plus ou moins de notes. **HANDS** (PIANO) : les deux mains estimées, gauche en
    orange, droite en bleu. Le diapason de l'enregistrement est celui mesuré par CHORDS (sinon il est mesuré sur la
    piste). Sa propre fenêtre, qui peut être ouverte à côté de MAGIC VIEW (MIDI). Depuis la 11.1.2, elle marche aussi avant la séparation : **OTHER** lit alors
    tout l'enregistrement (PIANO et VOICE demandent la séparation) ; **sens.** est un curseur ; pas de pédales dans cette vue.
    **11.5.0** : glissez la portée (gauche / droite) ou les notes qui tombent (haut / bas) pour amener un moment sous la
    barre de lecture - au relâcher, le lecteur va là (aussi dans MAGIC VIEW MIDI) ; la barre de la portée est au milieu
    (les notes d'avant et d'après) ; **PLAY / PAUSE** ici est celui du lecteur média. VOICE : les glissés, attaques et
    chutes entre les notes chantées (moins de 150 ms, à un demi-ton de la note qu'ils touchent) ne sont pas montrés. Les notes sont lues d'après le
    diapason que montre TUNING (le A4 de tout l'enregistrement).
    **STAFF > ALL** (11.5.0) : STAFF cliqué une deuxième fois montre toutes les parties à la fois, comme une partition
    chant-piano - les accords (de CHORDS), la VOIX, le PIANO (grande portée, seulement si le morceau en a un) et OTHER
    (grande portée : la basse et les autres instruments), à la place des notes qui tombent ; un clic de plus : éteint.
  - **FOLDERS** (11.2.0, à gauche de CHORDS) : vos dossiers de morceaux comme **playlists**, un clic pour changer (celui
    qui joue est coché). Un dossier chargé par LOAD > dossier s'ajoute tout seul ; **Add a folder...**, **Add this
    piece's folder**, **Remove**. **Recherche** (11.2.0) : un clic sur le nom du morceau ouvre la playlist avec un champ
    de recherche — au fil de la frappe, sans casse, accents ni ponctuation, chaque mot dans n'importe quel ordre ;
    Entrée ou un clic le joue, haut / bas pour se déplacer. 11.4.7 : les petits mots sont facultatifs (et, ou, de,
    la, the, and...) : les morceaux qui ont tous les mots d'abord, puis ceux à qui il ne manque qu'un petit mot
    (« d'amour et d'amitié » trouve « D'amour ou d'amitié »).
  - **TRANSP.** (11.2.0, à côté de Play at A4) : le morceau joué jusqu'à **6 demi-tons plus haut (+) ou plus bas (−)**,
    son tempo gardé (Signalsmith Stretch, MIT), en direct, après le La ci-dessus. Une prise MIDI reste en place (son
    ~0,1 s de traitement est compensé) ; les stems, un BOUNCE avec le média, CHORDS (accords renommés comme on les
    entend) et MAGIC VIEW suivent. 11.5.2 : pour l'écoute seulement - revient à 0 à chaque morceau et à chaque
    démarrage. Double-clic : 0.
  - **LEVEL** aussi à **-20 / -21 / -22 LUFS** et **CEIL.** jusqu'à **-7 dB** (11.2.0) ; le gain de LEVEL reste alors
    sous le CEIL. choisi. Le **Normalise** du BOUNCE a les mêmes trois niveaux, et son plafond true peak descend à -7 dBTP.
  - **-12 LUFS** (11.9.5, pour TikTok) : dans LEVEL, et dans **Normalise** du BOUNCE et de SCORE VIDEO. Un seul gain, jamais de
    limiteur : quand les crêtes ne le permettent pas, le son reste sous le plafond, et le BOUNCE dit le niveau atteint. Dans
    le lecteur, mettez CEIL. à -1 dB : à -7 dB, -12 LUFS est rarement atteint.
  - **LYRICS** (11.2.0) : PianoToLife écoute la **voix séparée** du morceau (séparée d'abord si besoin) et écrit ses
    paroles en place — whisper.cpp avec le modèle Whisper *large-v3-turbo* (MIT), sur votre ordinateur. Le modèle (1,6 Go) est
    téléchargé une fois, la première fois (barre de progression, CANCEL). **LANG** : AUTO ou la langue chantée (aide
    pour une voix courte ou peu claire ; 11.7.3 : une langue choisie est écrite aussitôt - AUTO / MULTI la trouvent). Le résultat est un fichier **.lrc** standard **à côté du fichier audio**, même
    nom (d'autres logiciels le lisent aussi ; demandé avant d'en remplacer un), gardé aussi dans le dossier Stems. Le
    bouton **LYRICS** s'allume quand le morceau a ses paroles ; un clic demande alors **FIND AGAIN / EDIT / CANCEL**.
    Un .lrc à vous à côté de l'audio passe toujours en premier.
  - **EDIT** (11.2.0) : le correcteur. **LRCLIB** (lrclib.net, une base de paroles gratuite) est interrogé tout de suite
    avec l'artiste et le titre (pris de « Artiste - Titre » dans le nom du fichier ; changez-les puis SEARCH) et la
    durée : les meilleures paroles sont proposées à gauche, les autres dans le menu (**SYNC** : avec leurs propres
    temps). À droite, les mêmes paroles **alignées sur la voix entendue**, à nouveau à chaque changement : vert = le mot
    est retrouvé dans la voix, jaune / orange = placé entre eux, bleu = temps de LRCLIB seul. **LRC SYNC** prend les
    temps de LRCLIB vérifiés sur la voix ; **SMART** aligne un texte simple (collé ou tapé). Clic sur une ligne à
    droite : lecture à partir d'elle ; **TAP** (touche T) : la ligne sélectionnée commence maintenant ; **OFFSET** :
    toutes les lignes plus tôt / plus tard ; **SAVE** : le .lrc à côté de l'audio, montré aussitôt dans SCREEN. Le
    moteur d'alignement est celui de PianoToLife. Les paroles sont pour votre usage
    personnel : PianoToLife ne distribue jamais de paroles.
  - **SCREEN : LYRICS ON / OFF** (11.2.0) dans sa barre : l'image seule (une vidéo qui montre déjà ses paroles).
  - **FFmpeg** (11.2.0, facultatif) : quand macOS ou Windows ne lisent pas un fichier (MKV, WebM, Opus, APE, WavPack,
    DSD, AC3, DTS, TS, VOB...), PianoToLife utilise **le FFmpeg installé sur votre ordinateur** (non fourni avec
    PianoToLife : sur Mac « brew install ffmpeg », sur Windows « winget install Gyan.FFmpeg » dans un Terminal, ou ffmpeg.org ; puis relancer PianoToLife). Il est trouvé
    tout seul, ou choisi dans **LOAD > FFmpeg...**. Son son est lu une fois dans le cache. Un fichier à **plusieurs
    pistes audio** (un film en plusieurs langues) : la piste est demandée une fois, puis un **clic droit sur le nom** (ou
    LOAD > Audio track) la change, au même endroit ; chaque piste a ses propres stems, paroles (*nom.t2.lrc*), accords
    et niveaux. L'image d'un MKV / WebM n'est pas encore montrée.
  - **Image des vidéos** (11.2.2) : quand le système ne sait pas décoder l'image d'une vidéo (AV1 sur un Mac M1 / M2,
    MKV, WebM, AVI...), SCREEN l'affiche par FFmpeg, décodée pendant la lecture, sans rien écrire sur le disque ; sans
    FFmpeg, il le dit. **FULL SCREEN** (SCREEN, CHORDS, MAGIC VIEW) couvre exactement l'écran de la fenêtre ; les autres
    écrans restent tels quels. Double-cliquez sur l'image, ou dans SCREEN utilisez le bouton **FULL SCREEN** (en haut à
    droite, dans la barre qui apparaît quand la souris bouge) : sur Mac, le bouton vert de la barre de titre est le plein
    écran de macOS, qui peut rendre les autres écrans noirs.
  - **AUDIO / VIDEO** (11.7.0) : PLAYED, STEMS READY et DUPLICATES sont chacun en deux - **PLAYED AUDIO / PLAYED VIDEO**,
    **STEMS READY AUDIO / VIDEO**, **DUPLICATES AUDIO / VIDEO** (selon l'extension du fichier).
  - **Dossiers virtuels** (11.2.3, dans FOLDERS) : **PLAYED** — les 500 morceaux joués en dernier, les plus récents en
    haut, rempli tout seul (on peut en retirer) — et **vos propres listes**. *New, edit, fill the virtual folders...*
    ouvre une fenêtre : à gauche un dossier de FOLDERS (avec une recherche), à droite un dossier virtuel — **ADD ▶** (ou
    double-clic), **FILES...** (n'importe où), **REMOVE**, **NEW...**, **RENAME...**, **DELETE**, **PLAY** (un double-clic
    joue à partir de ce morceau). Des liens seulement, rien n'est copié : chaque liste est un `.m3u` dans le dossier
    *SympResHost Virtual folders*, à côté des réglages. Un clic sur une liste dans FOLDERS la joue.
  - **VOL du lecteur** (11.2.3) : **0 dB** à chaque démarrage, pour entendre exactement le LUFS choisi dans LEVEL ; revient
    à 0 dB quand LEVEL ou CEIL. change ; double-clic : 0 dB. À la première ouverture, LEVEL est à -20 LUFS et CEIL. à -7 dB.
  - **Karaoké et OFFSET dans SCREEN** (11.2.4) : la ligne chantée se remplit de gauche à droite pendant qu'elle est
    chantée — sur les mots entendus par Whisper quand le morceau est passé par LYRICS, sinon régulièrement sur la ligne —
    et les lignes montent en douceur. **OFFSET** (dans la barre, de -1000 à +1000 ms, double-clic 0) : les paroles
    affichées plus tôt (+, le temps de les lire) ou plus tard (-), pour tous les morceaux ; le `.lrc` n'est pas modifié
    (l'OFFSET d'EDIT corrige le fichier d'un morceau).
  - **Dossier virtuel à gauche** (11.2.4) : dans la fenêtre des dossiers virtuels, la liste de gauche propose aussi les
    dossiers virtuels (PLAYED compris) : tout sélectionner (Cmd / Ctrl + A) puis ADD pour verser une liste entière dans
    une autre.
  - **PADS** (11.2.5, à gauche de FOLDERS) : 4 x 4 pads sur 5 pages (◀ ▶, elles glissent). Déposez des fichiers audio ou
    vidéo sur les pads (plusieurs fichiers remplissent les pads suivants), ou cliquez sur un pad vide ; chaque pad montre
    la pochette ou une image de la vidéo (par FFmpeg) et son nom. Clic : jouer. Clic droit : **MEDIA (A)** — dans le
    lecteur, comme un morceau (stems, paroles, SCREEN...) — ou **PAD (B)** — par-dessus tout, les pads B se cumulent, au
    niveau **PAD VOL** et sous le CEIL. du lecteur ; **TOGGLE** (un clic lance, un autre arrête) ou **HOLD** (joue tant
    qu'on tient) ; **MIDI LEARN** (puis jouez une touche, un pad ou un CC du périphérique choisi en haut) ; oublier son
    MIDI ; vider le pad. Clic droit sur ◀ ▶ : leur MIDI LEARN. Le MIDI des pads marche sur toutes les pages et fenêtre
    fermée. **STOP ALL** arrête tout. Fondus de 100 ms : ni pop ni clic. Rangés dans *SympResHost Pads.json*, à côté des
    réglages.
  - **STEMS READY** (11.2.5) : un dossier virtuel fait par PianoToLife — les morceaux déjà séparés (chaque séparation
    écrit *source.txt* dans son dossier Stems ; les plus anciens sont retrouvés depuis FOLDERS et les dossiers
    virtuels). Dans les listes (la playlist et sa recherche, les dossiers virtuels) et sur les pads, **un point vert et
    un nom en gras** les signalent.
  - **11.2.6 — LYRICS sur un morceau pas encore séparé** : LYRICS demande **BEST** (la voix séparée d'abord, le plus
    juste) ou **FASTER** (le morceau entier écouté d'un coup, bien plus rapide sans carte graphique ; corrigez avec
    EDIT), avec *Remember my choice* ; le choix se change dans le menu de LANG (*A piece not separated yet*). Les paroles
    trouvées sur le morceau entier sont gardées quand le morceau est séparé plus tard.
  - **11.2.6 — les boutons des fenêtres** : CHORDS, SCREEN, PADS, MAGIC VIEW (lecteur) et VIEW (MAGIC VIEW MIDI) ouvrent
    leur fenêtre, un 2e clic la ferme (sa place et sa taille sont gardées) ; le bouton est allumé tant que sa fenêtre est
    ouverte. Clic droit sur un bouton allumé : **Bring it to this screen**, et avec plusieurs écrans **Move it to screen
    N** (sa taille, le principal indiqué ; celui où elle est coché) — pour une fenêtre restée sur un écran éteint ou un
    projecteur.
  - **11.2.6 — RESET STEMS** (sous FAST / QUALITY) : après confirmation, les pistes séparées du morceau (FAST et QUALITY)
    sont supprimées de Samples/Stems ; ses paroles sont gardées ; le lecteur repart sur l'enregistrement, NO VOICE / NO
    PIANO éteints (un clic le sépare à nouveau). **RESET LYRICS** (dessous) : les paroles trouvées par PianoToLife pour le
    morceau sont supprimées (dans Samples/Stems, et le `.lrc` à côté de l'audio seulement si c'est PianoToLife qui l'a
    écrit ; un `.lrc` à vous n'est jamais supprimé ; les corrections faites avec EDIT sont perdues aussi) ; LYRICS les
    retrouve ensuite.
  - **11.2.6 — vitesses mesurées** (un morceau de 3 min 25) : Mac mini M2 Pro — FAST 48 s, QUALITY 99 s, LYRICS 8–9 s ;
    portable Windows avec une NVIDIA GeForce RTX 5050 Laptop (8 Go) — FAST 22 s, QUALITY 39 s, LYRICS environ 6 s. Sans
    carte graphique, une séparation peut prendre 20 à 30 minutes. Sous Windows, LYRICS utilise maintenant la carte
    graphique dédiée d'un portable (avant : la carte intégrée — environ une minute). **Aidez à compléter ces
    chiffres** : seulement avec un Mac Apple Silicon ou un PC avec une carte NVIDIA RTX, envoyez votre ordinateur, la
    durée du morceau et les temps FAST / QUALITY à pianotolife@outlook.com.
  - **11.3.0 — le dossier des stems** : clic droit sur FAST / QUALITY : **Choose the stems folder...**, **Back to
    Samples/Stems (this computer)**, **Show it**. Un dossier partagé sur le réseau (le dossier d'un Mac utilisé par un
    PC, ou l'inverse) permet à deux ordinateurs d'utiliser les mêmes stems : la séparation se fait sur l'ordinateur qui
    la demande, puis seul son résultat est copié dans le dossier partagé. Si le dossier choisi n'est pas joignable,
    Samples/Stems est utilisé en attendant.
  - **11.3.0 — les stems retrouvés par leur contenu** : les stems d'un morceau sont retrouvés d'après ce que contient le
    fichier, pas son chemin : un morceau déplacé, renommé ou joué sur un autre ordinateur retrouve ses stems et ses
    paroles. Les stems séparés avant la 11.3.0 sont retrouvés aussi (par le nom et la durée du morceau) et renommés
    une fois.
  - **11.3.0 — lu depuis la mémoire** : le morceau et ses stems sont lus en mémoire, comme le font les logiciels DJ, et
    le disque reste libre pendant que vous jouez (un fichier très long, de plus de 600 Mo, reste lu sur le disque). Sur
    le réseau, le morceau et ses stems sont préparés en arrière-plan (*Loading...*) : l'original joue d'abord, puis les
    stems. Un dossier ou un dossier virtuel sur le réseau est aussi lu en arrière-plan ; un morceau manquant est sauté
    quand vient son tour.
  - **11.3.0 — plus de clic au PLAY / STOP** : le lecteur repart du silence et STOP descend proprement à zéro.
  - **11.3.1 — dossiers réseau vraiment en arrière-plan** : sous Windows, les lecteurs réseau (M:, S:...) sont reconnus
    comme tels ; les morceaux, stems et listes qui s'y trouvent sont préparés en arrière-plan (la fenêtre n'attend
    jamais).
  - **11.3.1 — le morceau suivant préparé** : quelques secondes après le début d'un morceau, le suivant de la liste est
    lu en mémoire avec ses stems et ses paroles ; NEXT et la fin d'un morceau l'installent tout de suite.
  - **11.3.1 — les PADS en mémoire** : les fichiers de la page de pads affichée sont lus en mémoire à l'avance (1,5 Go
    au plus, les moins récemment utilisés retirés) ; un pad part tout de suite.
  - **11.3.1 — les dossiers** : la liste d'un dossier est gardée tant qu'il ne change pas (une seule question au disque au
    lieu de toute la liste) ; FOLDERS coche le dossier ou le dossier virtuel choisi ; STEMS READY montre tout de suite un
    morceau qui vient d'être séparé.
  - **11.3.3 — LIVE STEMS** : un clic sur **LIVE STEMS** sépare le morceau chargé tranche par tranche et le joue
    pendant ce temps. Le bouton décompte jusqu'à la première tranche (*LIVE STEMS 12*, *11*...) ; à 0 le morceau repart
    du début avec ses stems, et les tranches suivantes sont séparées pendant qu'il joue (la partie pas encore séparée joue
    telle qu'enregistrée, sans trou). Clic droit : la première tranche — **AUTO** (par défaut : la plus courte avec
    laquelle la lecture ne rattrape jamais la séparation, d'après la vitesse de votre ordinateur, apprise à chaque
    séparation, FAST et QUALITY à part) ou 10 à 60 s — et **At 0, turn on** : NO VOICE, NO PIANO, les deux, ou comme
    choisi. LIVE STEMS est éteint à chaque démarrage et à chaque nouveau morceau. CLEAN PIANO nettoie une fois le morceau
    entier séparé ; à la fin les stems sont gardés comme d'habitude. Morceaux jusqu'à 15 minutes (leurs pistes sont
    gardées en mémoire) ; un ordinateur trop lent pour suivre sépare comme d'habitude.
  - **11.3.3 — séparer sur un autre ordinateur** : la séparation utilise le processeur de l'ordinateur qui la fait. Pour
    garder libre celui sur lequel vous jouez, faites séparer par un autre ordinateur (un PC ou un Mac du même réseau) :
    sur **les deux** ordinateurs, clic droit sur FAST / QUALITY > **Choose the stems folder...** et choisissez le **même**
    dossier partagé sur le réseau, avec la même qualité (FAST ou QUALITY). Séparez les morceaux sur l'autre ordinateur ;
    ils apparaissent dans **STEMS READY** sur le vôtre dès que chacun est fini (un morceau n'y est écrit qu'une fois
    complet), et sont joués depuis la mémoire. Précautions : sur l'ordinateur où vous jouez, NO VOICE / NO PIANO / LIVE
    STEMS sur un morceau pas encore séparé le sépare sur place ; ne séparez jamais le même morceau sur les deux
    ordinateurs en même temps.
  - **11.3.3 — PREVIOUS NOT FINISHED** : un autre morceau affiché pendant que le précédent se sépare encore : dit en rouge
    à côté de son pourcentage (LIVE STEMS bloqué pendant ce temps ; CANCEL l'arrête).
  - **11.3.3 — LYRICS EDIT** : SAVE affiche *SAVED* ; **SAVE AND CLOSE** ; **CLOSE** ferme sans enregistrer (la croix de
    la fenêtre demande) ; **ANALYSE** fait comme LYRICS (grisé une fois le morceau écouté). Pendant une analyse, *ANALYSIS
    IN PROGRESS* et rien ne peut être modifié (PLAY et CLOSE seulement) ; à la fin la fenêtre se rouvre avec les nouvelles
    paroles. Elle suit le morceau qui joue : un autre morceau, elle se rouvre pour lui (des paroles ne sont jamais
    enregistrées dans le fichier d'un autre morceau). Le bouton LYRICS affiche **LYRICS C.** quand les paroles de
    PianoToLife ont été corrigées.
  - **11.3.4 — LOCAL / MASTER / FOLLOW** : avec deux ordinateurs sur le même dossier de stems partagé (voir plus haut),
    clic droit sur FAST / QUALITY sur chacun : **MASTER** sur celui où vous jouez, **FOLLOW** sur l'autre (**LOCAL**, par
    défaut à chaque démarrage : chaque ordinateur travaille pour lui-même). Sur le MASTER, NO VOICE / NO PIANO sur un
    morceau sans stems, ou LYRICS sur un morceau sans paroles, est demandé à l'ordinateur FOLLOW : *Separating on
    <ordinateur>...* ou *LYRICS asked to <ordinateur>...* s'affiche, et le morceau continue de jouer tel qu'enregistré.
    L'ordinateur FOLLOW retrouve le même morceau (même chemin, ou le même fichier sous un de ses disques : même nom,
    même taille, même contenu), l'affiche à l'arrêt dans sa playlist, le sépare à la qualité demandée (des stems déjà
    là, de n'importe quelle qualité, suffisent), puis fait ses paroles si c'est demandé et qu'il n'en a pas. Les stems et
    les paroles apparaissent sur le MASTER dès qu'ils sont prêts, sans recharger le morceau. Une nouvelle demande passe
    devant. Si l'ordinateur FOLLOW ne trouve pas le morceau (son dossier pas partagé, un autre disque), le MASTER affiche
    *<ordinateur> cannot find this piece* et le clic suivant travaille sur le MASTER ; si l'ordinateur FOLLOW ne répond
    plus depuis plus de 2 minutes, le MASTER travaille pour lui-même.
  - **11.3.4 — stems et paroles faits ailleurs, vus tout de suite** : tant que le morceau affiché n'a pas ses stems ou
    ses paroles, PianoToLife regarde toutes les 5 s si un autre ordinateur les a faits dans le dossier de stems ; ils
    sont utilisés tout de suite, sans PREV / NEXT.
  - **11.3.4 — glisser-déposer** : déposez des fichiers audio ou vidéo, un dossier ou un .m3u sur la fenêtre du lecteur
    média : comme LOAD (la playlist est remplacée ; plusieurs fichiers dans l'ordre de leurs noms ; un dossier rejoint
    FOLDERS). Des fichiers audio ou vidéo ou un dossier déposés sur la fenêtre principale ouvrent le lecteur média et
    s'y chargent (un .m3u déposé sur la fenêtre principale reste une playlist MIDI).
  - **11.3.5 — FOLDERS et les morceaux à côté du lecteur** : à gauche du lecteur, de la même hauteur, une colonne avec
    vos dossiers puis les dossiers virtuels (avec leur nombre de morceaux ; celui qui joue allumé) - un clic le charge
    comme le menu FOLDERS - et, à sa gauche, les morceaux de la playlist avec leur SEARCH (le morceau qui joue allumé, le
    point vert des stems et un **point bleu** quand le morceau a ses paroles) ; un clic le joue. La languette ◀ / ▶ les
    replie ou les ouvre (la fenêtre grandit vers la gauche, le lecteur ne bouge pas) ; retenu.
  - **11.3.5 — AUTO** (à côté de LOOP, désactivé par défaut) : désactivé, à la fin d'un morceau il reste là, remis au
    début (LOOP : il repart) - en live vous choisissez vous-même le suivant ; activé, le suivant démarre tout seul (LOOP :
    la playlist repart).
  - **11.3.5 — décompte** : un morceau joué depuis son début démarre après un décompte (5 s par défaut ; clic droit sur
    PLAY : désactivé, 5, 10, 20 ou 30 s), affiché sur PLAY et en très gros dans SCREEN ; PLAY à nouveau le lance tout
    de suite ; jamais pour un pad.
  - **11.3.5 — SPEED** (à côté du volume) : le morceau plus lent ou plus rapide, de 50 à 150 %, sa hauteur gardée
    (transparent d'environ 80 à 115 %) ; 11.5.0 : revient à 100 % à chaque morceau et à chaque démarrage ; double-clic 100 %. Les paroles, CHORDS et MAGIC
    VIEW suivent.
  - **11.3.5 — TUNING et le tempo** : Play at A4 reste un varispeed par défaut - le plus propre, car la hauteur d'un
    vieil enregistrement vient de la vitesse de sa bande (20 cents = 1,2 % de tempo). Clic droit sur le A4 : **Keep the
    original tempo** (la hauteur seule corrigée). Avec TRANSPOSE ou SPEED actifs, l'accordage passe dans le même
    traitement : le tempo est exact.
  - **11.3.5 — pads MEDIA** : un pad MEDIA démarre tout de suite et prend la main ; à sa fin, à STOP, au 2e clic
    (TOGGLE) ou au relâché (HOLD), le morceau de la playlist revient, là où il était. Clic droit sur un pad : **Start
    at...** (m:ss ou secondes), *Start where the media player is now*, *Start at its beginning* (affiché sur le pad :
    ▶ 1:23.5) ; pour MEDIA et PAD.
  - **11.3.5 — SCREEN** : **COVER** - la pochette de l'album (dans le fichier, ou cover.jpg / folder.jpg à côté)
    derrière les paroles d'un morceau audio ; **SPLIT** - chaque ligne longue en deux moitiés, l'une sous l'autre, pour
    que Size (maintenant jusqu'à 300 %) les agrandisse beaucoup ; **SCROLL** - STEP (ligne par ligne) ou **CREDITS**
    ▲ / ▼ : les paroles défilent sans s'arrêter, comme un générique de film, chaque ligne au milieu quand elle est chantée.
  - **11.3.5 — LYRICS EDIT** : l'artiste, le titre et l'album sont lus dans les tags du fichier (MP3, FLAC, M4A,
    MP4...) ; le nom du fichier seulement sans eux. Quand LRCLIB a une version montée autrement (un instrumental plus
    court ou plus long), ses lignes sont suivies jusqu'à la fin.
  - **11.3.6 — VIDEO** (SCREEN avant) : la même fenêtre, renommée. Dans le lecteur, **KARAOKE** à côté montre ou cache
    les paroles dans VIDEO (comme LYRICS ON / OFF dans VIDEO) ; activé, il ouvre VIDEO. En fenêtre, VIDEO garde le
    format 16:9. Sa barre garde LYRICS, FOR LIVE, **SETTINGS** et FULL SCREEN ; SETTINGS ouvre un panneau dans VIDEO
    (aussi sur un deuxième écran et en plein écran) avec COLOUR, COVER, SPLIT, FILL, STEP / CREDITS et les curseurs
    Text, Band, Size et Offset ; un clic à côté le referme. Le plein écran sur l'écran principal du Mac cache la barre
    des menus et le Dock tant qu'il dure.
  - **11.5.0 — clics droits dans le lecteur** : sur **VIDEO**, plein écran oui / non (fermée : l'ouvrir, ou l'ouvrir
    en plein écran), puis l'écran où elle est ; sur **KARAOKE**, toutes les options d'affichage - LYRICS, FOR LIVE,
    COVER, SPLIT, BALL, SCROLL, COLOUR, Size, Text, Band, Offset : + plus tôt, - plus tard, jusqu'à 1000 ms (par paliers ; SETTINGS dans VIDEO pour les valeurs
    entre deux) - appliquées tout de suite à VIDEO, même en plein écran sur un écran trop petit pour sa barre ;
    retenues si VIDEO est fermée. Avec deux écrans ou plus à côté de celui de PianoToLife, **Karaoke on its own screen**
    met les paroles dans leur propre fenêtre, en plein écran sur l'écran choisi, et VIDEO montre l'image seule (ouvrir
    VIDEO la ramène sur cet écran ; la fermer, ou « With the video », remet les paroles dans VIDEO).
  - **11.5.0 — EDIT LYRICS : WHISPER / LRC / MIX** : la liste au-dessus du texte propose WHISPER (les mots entendus, en
    lignes), chaque résultat LRCLIB tel quel (LRC) et son MIX - le LRC vérifié mot à mot sur ce que Whisper a entendu :
    là où ils diffèrent, le mot est surligné (orange : celui du LRC gardé, bleu : celui de Whisper), un clic prend
    l'autre. Dans la colonne WHISPER, double-cliquez un mot pour le corriger (clic droit : corriger, supprimer, ajouter
    un mot après) : les mots corrigés passent en vert, sont enregistrés avec le morceau et servent à WHISPER et au MIX ;
    les mots dont Whisper n'était pas sûr sont en ambre.
    **11.5.2** : un passage chanté qui manque au LRC (une intro, un couplet) est ajouté au MIX en lignes à part (en bleu),
    quand Whisper en était sûr ; chaque résultat LRCLIB montre « % heard » (ses mots qui sont chantés) et « % of the song »
    (la part de ce qui est chanté qu'il contient - une intro ou un couplet manquant le fait baisser).
  - **11.3.6 — les mots ne sont jamais coupés** : une ligne trop longue pour la fenêtre est dessinée plus petite (jusqu'à
    la moitié de sa taille), puis sur autant de lignes qu'il faut ; les lignes avant et après s'écartent pour lui faire
    de la place.
  - **11.3.6 — FOR LIVE** (barre de VIDEO ; pour un écran filmé au téléphone) : un contour noir épais autour des lettres,
    la ligne chantée encadrée, la ligne suivante en pleine couleur - dans tous les modes. **FILL** (SETTINGS) : OFF, toute
    la ligne à chanter s'allume d'un coup au lieu de se remplir pendant qu'elle est chantée.
  - **11.3.6 — duos** : qui chante une ligne, écrit à son début dans le .lrc - **HE :**, **SHE :**, **1 :**, **2 :**,
    **BOTH :**, **CHOIR :** (lus aussi : LUI, ELLE, ENSEMBLE, HIM, HER, CHOEUR...). Dans LYRICS EDIT, clic droit sur une
    ligne : qui la chante, *Rename all* (HE / SHE <-> 1 / 2, échanger les deux), ou *Who sings each word...* - un pinceau
    par chanteur, un clic ou un glisser sur les mots : ces mots sont écrits « (SHE: mots) » dans la ligne. Dans VIDEO, la
    marque s'affiche quand le chanteur change, chaque chanteur dans sa couleur. Vérifiez-les, puis SAVE.
  - **11.3.6 — LYRICS EDIT** : trois colonnes - les paroles proposées, **HEARD BY WHISPER** (ses mots avec leurs temps ;
    le mot entendu en ce moment allumé ; clic sur un mot : lecture à partir de lui) et les lignes alignées. **STOP** à
    côté de PLAY, **UNDO / REDO** (Cmd+Z / Cmd+Maj+Z) pour ce qui est tapé et les marques posées, **DELETE LYRICS** (ce
    que PianoToLife a trouvé pour ce morceau ; un .lrc à vous est gardé), la **langue** à côté d'ANALYSE (la même que LANG
    dans le lecteur). ANALYSE écoute la voix séparée quand elle existe, sinon le morceau entier. Les lignes ajoutées,
    collées ou déplacées gardent les temps de LRCLIB même sans mots entendus ; les paroles enregistrées ici (ou avec des
    marques de duo) sont gardées quand la fenêtre se rouvre.
  - **11.3.6 — LYRICS trouve les mots plus souvent** : Whisper commence là où le chant commence (un enregistrement live
    avec des cris ou un long instrumental avant la voix), ses notes sur le son (« [Musique] », « (applaudissements) »...)
    sont retirées, les longs silences raccourcis, AUTO trouve la langue sur les 30 s les plus chantées, et s'il n'entend
    presque rien il réécoute sur le processeur, puis le morceau entier. Quand rien n'est trouvé, un dossier
    « lyrics (failed) » dans le dossier Stems du morceau garde ce qui a été donné à Whisper et ce qu'il a répondu.
  - **11.3.6 — lecteur** : SEARCH trouve aussi les morceaux par leurs tags (artiste, titre, album ; sans casse ni
    accents), affichés en gris à côté du nom. Clic droit sur un morceau : **Tags...** - les tags modifiés et écrits dans
    le fichier par FFmpeg (le son copié tel quel ; l'original à la Corbeille ; ses stems et paroles le suivent) - et
    **Show in Finder** (Mac) / **Show in Explorer** (Windows). Un double-clic sur un morceau le joue. La colonne des
    morceaux s'élargit ou se rétrécit par son bord gauche (double-clic : retour). **VOICE** et **PIANO** : cette piste
    seule (rangée des stems), CLEAN PIANO sur sa propre ligne en dessous.
  - **11.3.6 — accordage HOST** (TEMPERAMENT, Piano Model) : la hauteur de chaque touche est son premier partiel quand la
    capture l'a mesuré ; la droite des partiels (inharmonicité) ne sert que là où il manque - moins de fausses
    corrections dans l'aigu avec FIX KEYS.
  - **11.3.7 — boutons des chanteurs** (sous les stems, quand les paroles ont des marques de duo) : **LEAD** (les mots
    sans marque, quand d'autres en ont une), **HE**, **SHE**, **1**, **2**, **3**, **4**, **BOTH**, **CHOIR** - seulement
    ceux que les paroles utilisent. Allumé : ce chanteur est entendu ; plusieurs peuvent être allumés ; aucun : toute la
    voix. Les mots des chanteurs non allumés sont retirés de la voix, sans interruption entre eux quel que soit le
    silence, pour que vous chantiez leur partie. NO VOICE passe d'abord (toute la voix retirée). Clic droit sur NO
    VOICE : **CUT** (quand la voix part) et **BACK** (quand elle revient), de -1200 à +1200 ms, -300 par défaut ;
    **FADE OUT** et **FADE IN** (0 à 500 ms, 100 par défaut). Une marque en début de ligne (HE :) vaut pour les lignes
    suivantes, jusqu'à la prochaine ; « (SHE: mots) » seulement pour ces mots. Marques **3** et **4** pour quatre
    chanteurs.
  - **11.3.7 — VIDEO** : **BALL** (SETTINGS, à la place du remplissage pâle) : une balle saute de mot en mot au-dessus de
    la ligne chantée, sur chaque mot quand il commence. Les lignes ne se chevauchent jamais ; après un saut du lecteur,
    VIDEO suit tout de suite.
  - **11.3.7 — LYRICS EDIT** : un clic sur une ligne la joue tout de suite ; les colonnes ne bougent pas sous la souris.
    La ligne choisie à droite : **◀ 1 / ◀ .1 / .1 ▶ / 1 ▶** (ou les flèches, Maj : 1 s) la déplacent, Cmd+Z annule le
    dernier déplacement, SAVE garde les temps ; sa ligne est allumée à gauche. **TIMES** - **AUTO** : les temps des
    paroles quand ils collent à la voix, sinon **VOICE** : calées sur la voix, les lignes non entendues étirées entre
    celles entendues (une reprise chantée plus lentement ou plus vite) ; **LRC** : les temps des paroles tels quels. En
    VOICE, les lignes que cette version ne chante pas sont grisées et non enregistrées (clic droit : *Sung here*). Les
    mots sont aussi comparés par leur son (un mot entendu un peu autrement est retrouvé). Les paroles sont enregistrées
    d'elles-mêmes avant *Who sings each word...* et à son OK - la coupure de la voix suit tout de suite ; les mots du
    chanteur de la ligne sont montrés dans sa couleur. Le menu des langues a **MULTI** pour une chanson en deux langues
    (une passe dans chacune). Les résultats LRCLIB sont classés d'après ce que Whisper a entendu (les mots hors
    parenthèses) : **% heard** à côté de chacun.
  - **11.3.7 — LYRICS** : le début du chant est retrouvé en remontant jusqu'à 4 s de calme.
  - **11.3.7 — BOUNCE ALL** : les morceaux peuvent être *From this piece to the end of the playlist* ; chaque morceau
    attend que le précédent soit écrit (2 minutes au plus), sinon il est sauté et listé à la fin ; le temps restant est
    affiché. Un bounce rapide ne recommence plus en temps réel pour un long silence de la musique (pauses entre les
    mouvements) ; quand il le fait, la note dit où le son avait un trou.
  - **11.3.7 — MASTER / FOLLOW** : CANCEL sur le maître arrête une séparation qu'il a envoyée ; RESET STEMS / RESET
    LYRICS sur le maître est refait sur le suiveur. Windows : la liste des morceaux ne remonte plus pendant la lecture
    de leurs tags.
  - **11.3.7 — ANALYSE DUO** est mis de côté dans cette version : posez les marques à la main (clic droit sur une ligne,
    *Who sings each word...*).
  - **11.3.8 — LYRICS avec Whisper large-v3-turbo** (MIT) : un modèle de reconnaissance plus grand, téléchargé une fois
    (1,6 Go) à la place de small - beaucoup moins de mots faux, presque aussi rapide avec une carte graphique (plus lent
    sur le processeur seul). Les morceaux déjà faits gardent leurs mots : ANALYSE (ou RESET LYRICS) pour les réécouter
    avec lui. Les boucles de Whisper (le même mot écrit encore et encore, serré) sont retirées ; deux mots courts chantés
    comme un seul (« elle l'a ») sont retrouvés en place.
  - **11.3.8 — LYRICS EDIT** : **FIND / REPLACE** au-dessus des paroles de gauche - FIND (mots entiers, majuscules ou
    non ; le nombre trouvé affiché ; jamais une marque de duo), REPLACE, **NEXT** (le suivant remplacé), **REPLACE ALL**
    (Entrée), **CLEAR** ; UNDO annule chaque changement. Une ligne ajoutée (sans temps à elle) prend le temps où Whisper
    l'a entendue ; deux lignes ne sont jamais placées à moins d'une demi-seconde l'une de l'autre.
  - **11.3.8 — VIDEO** prend tout de suite un changement de temps enregistré dans LYRICS EDIT (avant : seul un changement
    de texte était vu).
  - **11.3.8 — bounce rapide** : un trou n'est compté que si le son s'arrête au milieu d'une note (encore fort juste
    avant) ; un silence de la musique, même court, ne fait plus recommencer le bounce en temps réel.
  - **11.4.1 — la liste et le dossier des stems** : sous les morceaux, **BY TAGS** (Artiste - Titre, le nom du fichier
    s'il n'a pas de tags) ou **BY FILES**, retenu. **DUPLICATES** (un dossier virtuel fait par PianoToLife, comme STEMS
    READY) : les morceaux de vos FOLDERS et dossiers virtuels qui semblent être là deux fois, côte à côte - même nom ou
    mêmes tags (ce qui est entre parenthèses est gardé quand cela nomme une version : Club Mix, Edit, Live... ; « Official
    Video », « Remastered » et les numéros de piste sont ignorés) et même durée à 2 s près, ou le même fichier ; un audio
    n'est jamais mis avec une vidéo. **FOLDERS > Clean stems...** : DELETE STEMS WITHOUT AUDIO (le morceau supprimé -
    seulement si son dossier est là ; ses paroles aussi), DELETE FAST IF QUALITY EXISTS, ou les morceaux choisis dans une
    liste (leurs pistes supprimées, leurs paroles gardées) ; chacun demande d'abord. **KEEP STEMS** (à côté de CLEAN
    PIANO, cet ordinateur, activé par défaut) : désactivé, les pistes séparées d'un morceau sont supprimées quand on passe
    à un autre (ses paroles gardées) - en LOCAL seulement, jamais en MASTER / FOLLOW. **STEMS READY et les points**
    viennent d'un index gardé dans le dossier des stems (*PianoToLife stems index.txt*), rempli par tous les ordinateurs
    (11.4.2 : chaque morceau par son nom de fichier et ses tags, jamais un chemin - chaque ordinateur le retrouve dans ses
    propres dossiers) :
    la même liste sur chacun, que le dossier soit sur cet ordinateur, sur l'autre ou sur un disque partagé ; **FOLDERS >
    Reanalyse the stems index** relit tous les dossiers de stems. CANCEL est à côté de PREPARE STEMS pendant la
    préparation ; la ligne à côté ne dit plus que ce qui ne va pas. MASTER / FOLLOW : PREPARING n % montre la vraie
    progression du suiveur ; le suiveur prend la langue des paroles du maître (et la garde) ; RESET LYRICS / RESET STEMS
    sont faits sur les deux.
  - **11.4.0 — des boutons plus clairs** : **FIND LYRICS (AI)** quand le morceau n'a pas encore de paroles (puis LYRICS,
    ou LYRICS C. une fois corrigées) ; **EDIT LYRICS** (anciennement EDIT). L'état des stems est un bouton au début de sa
    ligne : **PREPARE STEMS** (un clic sépare le morceau une fois - gardé, jamais refait), **PREPARING n %** (CANCEL à
    côté), **STEMS READY** (vert : NO VOICE, NO PIANO, VOICE, PIANO et CLEAN PIANO jouent tout de suite).
  - **Place sur le disque** (11.2.1) : un fichier que le système ne lit pas directement — le son d'une vidéo, un format
    décodé par FFmpeg ou une autre piste audio — est décodé une fois et **gardé** dans un cache (Mac : `~/Library/
    Application Support/PianoToLife/Video sound` ; Windows : `%APPDATA%\PianoToLife\Video sound`), les 30 plus récents ;
    un long film peut dépasser 1 Go. Vous pouvez effacer ce dossier quand vous voulez : il est refait au besoin. Les
    fichiers ordinaires (MP3, FLAC, WAV, AIFF, M4A...) sont lus directement, jamais copiés. Les stems (150 à 200 Mo par
    morceau) et le modèle Whisper (1,6 Go) vont dans votre dossier de samples.
  - **Internet** (11.2.0) : PianoToLife ne va sur Internet que si vous le demandez — pour télécharger une fois le modèle
    Whisper, et quand EDIT cherche des paroles sur LRCLIB (seuls l'artiste, le titre et la durée sont envoyés). Rien
    d'autre, rien sur vous.
  - MEDIA est une **option (19 EUR ou 19 USD minimum, paiement unique, sans abonnement ; 29 jusqu'à la 11.8.2)**.
    Depuis la 11.9.0, elle réunit le lecteur MEDIA, **VIEW** (la vue du lecteur MIDI) et **SCORE** (le lecteur de
    partition, .MXL jusqu'à la 11.9.3) : chacun de ces trois boutons ouvre une fenêtre qui montre ce que fait l'option et le lien PayPal, tant
    que le mot de passe n'est pas saisi. Écrivez « Media » dans le message PayPal et vous recevez le mot de passe par
    e-mail. **Buy Me a Coffee** convient aussi (buymeacoffee.com/olivierfra7) : envoyez ensuite une copie du paiement à
    pianotolife@outlook.com. Une fois saisi, le mot de passe est retenu sur cet ordinateur. Il n'y a plus d'essai
    (jusqu'à la 11.8.2 : TRY, 3 minutes de lecture par session, et VIEW était libre).
  - **Boucle MIDI** (11.0.0) : LOOP dans le menu LOAD MIDI répète maintenant aussi un seul fichier MIDI.
- **Vue compacte** : réduit l'interface à une petite barre pendant que vous jouez (11.2.1 : sans infobulles). Depuis la 10.4.2, elle garde aussi ce
  qui sert en jouant : le lecteur MIDI et METRO (application autonome), l'accord joué, un clavier éclairé et cliquable,
  TRUE PEAK et LUFS, et depuis la 10.6.2 la liste des presets (les instruments en mode SAMPLER). Depuis la 10.6.3, la
  barre compacte s'affiche toujours à 100 % ; la taille choisie (90 / 80 % ; depuis la 10.9.8 aussi 70 / 60 / 50 %) vaut pour la fenêtre complète. Depuis la
  10.7.0, elle a aussi VOL, et depuis la 10.8.1 OUTPUT et le vumètre, dans sa colonne de droite (voir la section 11).
  Depuis la 10.9.6, **HOST | SAMPLER** remplace le mode de pédale : on change de mode et on choisit ses presets dans
  l'un ou l'autre depuis la barre compacte (le mode de pédale reste dans la fenêtre complète).
- **Vue de la mécanique des étouffoirs** : les étouffoirs et les cordes en direct (touches tenues en orange), sans
  coût CPU. Depuis la 10.4.0 :
  - **un clavier de 88 touches** sous les cordes s'allume avec elles ; sa couleur suit la vélocité (pâle = doux,
    orange plein = fort), plus pâle pour les notes gardées par la pédale (bien plus pâle depuis la 11.1.6 avec les couleurs de vélocité) ; **clic droit** (11.1.1) : orange, **couleurs de vélocité** (vert, jaune, orange, rouge) ou orange vers rouge — aussi pour le clavier compact ; depuis la 11.1.2, les deux sont dessinés en relief, comme dans MAGIC VIEW. **Cliquez dessus pour jouer** : plus bas sur
    la touche = plus fort ; glissez sur les touches pour un glissando. Ces notes suivent le même chemin que votre
    clavier (HOST et SAMPLER, MIDI Monitor, ENGINE MIDI REC) ;
  - **l'accord joué**, en grand à gauche de BODY : les touches tenues et les notes que les pédales font sonner.
    Seuls des noms d'accords s'affichent (C, Am7, Cmaj7/E… ; depuis la 10.9.7 aussi les accords de 13e : Cmaj13, C13, Cm13 ; depuis la 10.9.9 Cmaj11 et Cm(maj11)). Un accord tenu à la main gauche reste affiché pendant
    une mélodie à la main droite, et se complète quand la mélodie l'enrichit.
- **Taille d'affichage et petits écrans** (10.9.8) : le menu à gauche de la version propose **100 / 90 / 80 / 70 / 60 /
  50 %**. Au démarrage, si la fenêtre ne tient pas dans l'écran, PianoToLife prend la plus grande taille qui tient (pas
  mémorisée : sur un écran plus grand, votre taille revient) — par ex. un portable 1920 × 1080 avec la mise à l'échelle
  Windows à 125 % (80 %) ou 175 % (50 %, à peu près la taille du 100 % sur un écran normal). La fenêtre de
  l'application autonome garde toujours sa barre de titre dans l'écran, et après un changement de taille toute la
  fenêtre revient dans l'écran.
- **Accessibilité** : l'interface fonctionne avec les lecteurs d'écran (Narrator / NVDA, VoiceOver) et au clavier.

---

### Partitions : SCORE, SCORE VIDEO, IMPROVE WITH SCORE, TEMPO et TRANSPOSE (11.9.0)

Tout ceci fait partie de l'option MEDIA (voir MEDIA plus haut).

- **SCORE** (fenêtre principale, à droite de MIX ; .MXL jusqu'à la 11.9.3) : votre partition dans sa propre fenêtre, pour le
  jeu en direct.
  - **Le menu** : vos **favorites**, les **dix dernières** partitions ouvertes, **Open a score...** (MusicXML : .mxl, .musicxml,
    .xml) et **Open a PDF score...** (11.9.4). **OPEN SCORE...**, dans la fenêtre, ouvre le même menu. Un clic sur SCORE quand la
    fenêtre est ouverte la ferme. La dernière partition revient toute seule.
  - **L'étoile** (11.9.4), à côté de OPEN SCORE... : cette partition parmi vos favorites, ou non. PianoToLife retient
    l'emplacement du fichier, pas une copie : une favorite introuvable est montrée en gris ; cliquez dessus pour la retrouver
    ou l'enlever.
  - **LIST** (11.9.7, à droite de l'étoile) : les partitions d'un concert, dans l'ordre (.mxl et PDF ensemble). **ADD...** (cette
    partition, les favorites, les récentes, des fichiers), **UP / DOWN / REMOVE / CLEAR**, puis **START FROM THIS PIECE**. Tourner
    après la dernière page ouvre le morceau suivant à sa première page ; reculer depuis la première page ouvre le morceau d'avant à
    sa dernière page. Le haut de la fenêtre montre où vous en êtes et ce qui vient ensuite. Un fichier introuvable est sauté, et
    PianoToLife le dit.
    - Le nom en haut du panneau ouvre le menu de **vos listes** : une nouvelle, renommer, copier, supprimer.
    - Les pages tournent avec les mêmes pédales et touches qu'un PDF (**PEDAL...** ouvre le même menu que TURN...). La pédale de gauche
      de votre piano ne tourne que les pages d'un PDF : sur une partition qui vous suit, elle reste l'una corda.
    - Pendant 0,7 seconde après l'ouverture d'un morceau, un second appui ne fait rien. La molette et EDIT ne changent jamais de
      morceau. Ouvrir une partition par le menu SCORE fait sortir de la liste.
  - **Une partition PDF** (11.9.4) : elle est lue quand elle vient d'un logiciel de partition (MuseScore, Sibelius, Finale...) ;
    un scan est montré page par page (plus bas). Les notes,
    le rythme, les reprises et codas, le tempo et les noms d'accords sont lus sur votre ordinateur. À côté du PDF sont écrits
    **nom.mxl** (la partition, ouverte aussitôt ; vous pouvez l'ouvrir dans un logiciel de partition pour la corriger) et
    **nom.mid** (le morceau tel qu'il se joue, reprises suivies). Un .mxl du même nom qui ne vient pas de PianoToLife n'est
    jamais remplacé.
    Un message dit ensuite combien de mesures ont été lues, **lesquelles vérifier** (leurs durées ne tombent pas juste ;
    comptées à partir de 1, levée comprise) et ce qui a été réparé. Une mesure non signalée peut quand même contenir une
    fausse note.
    Lus depuis la 11.9.6 : les nuances (pp à ff, sf...), les soufflets, cresc. et dim., les trilles, mordants et gruppettos, la
    pédale (Ped. et crochets), les triolets écrits sans leur 3, et beaucoup de PDF refusés avant. Un .mxl fait par une version
    plus ancienne est refait tout seul à l'ouverture, si son PDF est à côté et si vous ne l'avez pas modifié dans un autre
    logiciel.
    Pas lus : les liaisons de phrasé, accents, doigtés, paroles ; les trémolos, quartolets et septolets. D'un système de plus
    de trois portées, la première et les deux dernières sont lues.
  - **Un PDF page par page** (11.9.6) : un scan, ou un PDF qui ne peut pas être lu, s'ouvre avec ses propres pages, deux à la fois.
    Leurs marges blanches sont enlevées. Là, PianoToLife ne suit pas votre jeu : c'est vous qui tournez les pages.
    - **- / +** : une page, ou 2, 3, 4, 6 ou 8 pages à la fois (pour un écran large : PianoToLife les range dans les rangées qui donnent
      les plus grandes notes, deux rangées de quatre sur un écran 21:9) ; ou une **demi-page** (half page) : le haut d'une page sur toute la largeur de la fenêtre, puis le
      bas - les notes sont environ deux fois plus grandes qu'avec deux pages. La page est coupée entre deux lignes de musique.
    - **La première page seule** (dans TURN... ; 2, 4, 6 ou 8 pages) : pour un PDF qui commence par une couverture ou une
      image, une place vide est laissée avant la page 1, et 2-3, 4-5... sont côte à côte. C'est retenu pour chaque PDF.
    - **PDF** : pour une partition lue, ce bouton passe de la partition aux pages du PDF, et retour (pour comparer une mesure).
      Depuis la 11.9.7, il ouvre la page de la mesure où vous êtes et éclaire cette mesure pendant deux secondes ; vous retrouvez la
      même mesure au retour (une partition qui ne vient pas de ce PDF : à peu près au même endroit).
      PianoToLife retient votre choix pour chaque partition, et rouvre un PDF à la page où vous l'avez laissé.
    - **Tourner les pages** : un clic à droite ou à gauche, la molette, **Page haut / Page bas**, les flèches, Espace.
    - **Un pédalier Bluetooth** est un petit clavier : choisissez son réglage **Page haut / Page bas** (Page up / Page down), et
      associez-le dans les réglages Bluetooth de l'ordinateur. Ces deux touches tournent les pages depuis toutes les fenêtres
      de PianoToLife (PianoToLife doit être le programme au premier plan).
    - **TURN...** : un bouton ou une pédale de votre contrôleur **MIDI** pour la page suivante et la précédente (LEARN), ou la
      pédale de gauche de votre piano : elle tourne les pages tant qu'elles sont affichées, et redevient l'una corda le reste
      du temps. **Une page à la fois** (one page at a time) : la page déjà jouée change, les autres restent ; un trait bleu marque
      la page à jouer.
    - **EDIT** : FINGERS (cliquez un endroit, tapez 1 à 5), TEXT, COLOUR (tirez un cadre ; cliquez-le : une autre couleur, puis
      rien) et GLASSES s'écrivent sur la page. Glissez une annotation pour la déplacer ; Retour arrière efface le doigt choisi.
      Le PDF n'est jamais modifié. Les annotations des pages et celles de la partition sont séparées.
  - La partition est mise en lignes, comme une page imprimée. **- / + bars a line** : un maximum de mesures par ligne
    (une ligne trop serrée pour être lue passe sa dernière mesure à la suivante). **- / + lines** : les lignes de la
    page ; moins de lignes, des portées plus grandes.
  - **Le suivi** : jouez, la mesure où vous êtes est trouvée d'après vos notes et surlignée. La ligne jouée reste la
    deuxième de la page (la première quand la page montre une ou deux lignes) ; tout remonte d'une ligne quand vous
    passez à la suivante. Inutile de jouer en mesure, et une main seule suffit le plus souvent. Après un arrêt d'une seconde ou deux,
    vous pouvez reprendre n'importe où.
  - **Un clic sur une mesure** : vous y êtes (quand le lecteur vous a perdu, ou pour travailler un passage).
    **La molette** : regarder ailleurs dans le morceau ; la prochaine mesure jouée ramène la page.
  - **- / + transpose** (-12 à +12) : la partition réécrite dans un autre ton, avec son armure et ses altérations.
    Jouez-la dans ce ton : la page vous suit. Non retenu à la fermeture de PianoToLife.
  - **La partie** : quand le fichier contient une voix ou un instrument et un piano, les deux sont montrés, la voix au-dessus du
    piano (11.9.6) ; une liste choisit l'un ou l'autre. La page suit le piano. Une partie sur une portée est dessinée sur une
    portée.
  - **NAMES** (11.9.6) : le nom des notes loin de la portée (C, D, E...), à partir de la deuxième ligne supplémentaire ; un seul nom
    par accord.
  - **EDIT** (11.9.4) : écrire sur la partition. Une deuxième rangée de boutons s'ouvre ; Échap ou EDIT la ferme, ce que vous
    avez écrit reste affiché.
    - **FINGERS** : la note à doigter est entourée en orange. **1 à 5** écrit le doigt et passe à la note suivante (un accord :
      de sa note la plus basse à la plus haute). **Espace** ou flèche droite : sauter. Flèche gauche : reculer. **Retour
      arrière** : reculer et effacer. Suppr : effacer. **Haut / Bas** (ou le bouton RIGHT HAND / LEFT HAND) : l'autre main.
      **Cliquez une note, ou jouez-la sur votre clavier** : vous y êtes. Les doigts de la main droite sont écrits au-dessus,
      ceux de la main gauche au-dessous. Sur un clavier français, la rangée des chiffres marche sans Maj.
    - **TEXT** : cliquez une note, tapez quelques mots, Entrée. Cliquez les mots pour les changer ; vides, ils sont effacés.
    - **COLOUR** : cliquez une mesure : vert, rose, bleu, rien. Glissez sur plusieurs mesures.
    - **GLASSES** : cliquez une note : une paire de lunettes au-dessus (attention !). Un autre clic l'efface.
    - **UNDO** (Cmd + Z ; Ctrl + Z sous Windows) : le dernier changement annulé.
    Tout est enregistré tout seul dans **nom.annotations.json**, à côté de la partition, qui n'est jamais modifiée : gardez les
    deux fichiers ensemble quand vous les déplacez. Une annotation appartient à sa note : elle la suit quel que soit le nombre
    de mesures par ligne. Quand la partition est transposée, les doigtés sont en gris (ils conviennent rarement à un autre
    ton). Les annotations ne sont pas montrées dans SCORE VIDEO, dans le VIEW MIDI ni dans les exports.
  - **SCREEN** (11.9.6) : plein écran (Échap : retour à la fenêtre), l'écran de la fenêtre principale de PianoToLife, l'écran principal, ou
    l'écran 1, 2, 3... Le même menu : clic droit dans la fenêtre, ou sur SCORE quand elle est ouverte.
  - Il lui faut les notes d'un clavier MIDI (il n'écoute pas un piano acoustique).
  - Pas encore dessinés dans cette fenêtre : les liaisons de phrasé, et les liaisons de tenue qui passent d'une ligne à l'autre ;
    les accords chiffrés.
- **SCORE VIDEO** (deuxième ligne du VIEW MIDI et de MAGIC VIEW) : une vidéo de la partition qui apparaît au fil du jeu.
  - Dans le **VIEW MIDI** : une seule fenêtre - **SCORE (MusicXML)...** ou **NONE**, l'image, la vue, les réglages du
    son (ceux du BOUNCE) - puis **Export...** demande le fichier. Le son est votre MIDI joué par votre piano.
  - **Une prise jouée sur un enregistrement** (11.9.8, VIEW MIDI) : pour une prise faite avec REC pendant que le lecteur média jouait (REC and
    PLAY with the MIDI), la liste **Sound** propose le piano **et le média, comme joués**, avec MUTE, SOLO et niveau tels qu'ils sont
    maintenant, ou le piano seul. Coupez le piano d'un concerto, enregistrez le vôtre : la vidéo a votre piano, l'orchestre, et la partition
    qui suit votre jeu.
  - Dans **MAGIC VIEW** : la partition est celle donnée à IMPROVE WITH SCORE ; le son est l'enregistrement tel quel.
  - **Sans partition** (VIEW MIDI) : la partition est écrite d'après les notes - sur les mesures du fichier MIDI quand
    il en a ; sinon (une prise jouée librement), sur des temps trouvés d'après les notes, au tempo trouvé, à sa moitié
    ou à son double, avec une mesure à 3 ou 4 temps trouvée (ou choisie) ; ou **as played** : les notes à leur instant,
    sans mesures ni valeurs.
    Depuis la 11.9.8, les mesures d'une prise jouée librement sont trouvées par le même modèle que dans MAGIC VIEW ; celles d'un fichier MIDI
    ne servent que si les notes tombent dessus. Les lignes sur les notes qui descendent et GO TO BAR suivent toujours le fichier.
  - **View** : la partition ; la partition au-dessus des notes qui descendent et du clavier ; les notes et le clavier
    seuls ; **la page** (11.9.1), seule ou au-dessus des notes qui descendent et du clavier. De nombreuses
    présentations, de la plus classique à la plus artistique.
  - **Les clés, l'armure et le chiffrage** (11.9.2) restent à gauche de la partition qui défile, dans la vidéo comme dans les
    vues, et changent quand la musique atteint un changement.
  - **La page** (11.9.1, « The page ») : 2, 3 ou 4 mesures de la partition (liste **Page**), immobiles, comme sur une
    page imprimée ; un trait vertical les parcourt au rythme même du pianiste. Quand le trait arrive au milieu de
    l'image (avec 2 mesures : la fin de la première ; avec 3 : le milieu de la deuxième ; avec 4 : la fin de la
    deuxième), la première mesure sort et la suivante entre. Au-dessus des notes qui descendent et du clavier, une
    image de téléphone laisse aux notes toute la place sous la ligne de partition. La page demande une partition avec
    des mesures (le MusicXML, ou celle écrite d'après les notes) : avec « as played », la vidéo reste la partition qui
    défile. Les liaisons de phrasé ne sont pas dessinées dans la page ; les tenues, pédales et soufflets qui dépassent
    la dernière mesure montrée sont coupés.
  - **Where** (la partition qui défile) : les notes apparaissent à droite (on voit plus de ce qui a été joué), au
    centre ou à gauche ; ou (11.9.1) **2, 3 ou 4 mesures déjà jouées restent à gauche** - la partition est alors
    dessinée plus petite quand ces mesures ne tiendraient pas dans la largeur (image de téléphone, mesures longues).
  - Les listes sans effet dans la vue choisie sont grisées (11.9.2) : **Page** quand la partition défile, **Where** avec la page.
    **Background** : blanc sur noir, ou noir sur blanc. Pour poser la partition sur une autre vidéo, gardez blanc sur
    noir et utilisez le mode de fusion « Écran » de votre logiciel de montage.
  - **Picture** : 1280 x 720, 1920 x 1080, ou 1080 x 1920 pour un téléphone. **Fichier** : .mov (le son du BOUNCE tel
    quel, sans perte) ou .mp4 (AAC 256 kb/s).
  - **Mac** : rien à installer. **Windows : il faut FFmpeg** - dans PowerShell, `winget install -e --id Gyan.FFmpeg`,
    puis relancez PianoToLife ; il trouve FFmpeg tout seul (ou choisissez-le dans MEDIA > LOAD > FFmpeg...). Sans
    FFmpeg, aucune vidéo n'est écrite.
  - **PREVIEW** (11.9.1, VIEW MIDI) : dans la fenêtre SCORE VIDEO, View, Where, Background et Page agissent tout de
    suite sur le SCORE du VIEW derrière la fenêtre (ils sont retenus même après Cancel) ; **PREVIEW**, à côté
    d'Export, retient tous vos choix, ferme la fenêtre et les montre dans le VIEW, sans écrire de fichier.
- **Le VIEW MIDI (VIEW)** :
  - **8va et 8vb** (11.9.3), sur les portées et dans la partition écrite d'après les notes : une note seule, ou un accord hors de
    la portée, à 3 lignes supplémentaires ou plus, est écrit une octave plus près. Un accord qui a au moins deux notes dans la
    portée est écrit normalement. Dans la partition écrite d'après les notes, une main qui reste loin du côté de l'autre change
    de clé. Un .MXL garde sa propre écriture.
  - **STAFF** fait STAFF, **SCORE**, éteint. SCORE : la partition gravée au-dessus des notes qui descendent, qui défile
    avec le morceau ; faites-la glisser à la souris pour vous déplacer. Sans partition, elle est écrite d'après les
    notes, comme pour SCORE VIDEO. Depuis la 11.9.1, elle montre la présentation choisie pour la vidéo (vue, place
    des notes, fond, la page et son nombre de mesures) ; le VIEW garde ses propres notes qui descendent.
  - **IMPROVE WITH SCORE** (WITH .MXL jusqu'à la 11.9.3) : la partition du morceau (MusicXML, ou une partition PDF), calée sur ce que vous avez joué. Elle est refusée quand
    moins de 40 % de vos notes s'y retrouvent (un autre morceau, un autre arrangement).
    Les reprises, les fins 1 et 2, D.C., D.S. et la coda écrites dans la partition sont suivies (11.9.4) : elle est essayée avec
    et sans elles, la meilleure est gardée (« repeats followed »).
    Un clic droit sur le bouton ouvre toujours son menu : une autre partition, ou le retour à la partition écrite d'après les
    notes (11.9.3).
  - **TEMPO** (40 à 150 %, double-clic : 100 %) et **TRANSPOSE** (-12 à +12, double-clic : 0) : le MIDI joué et montré
    plus lentement, plus vite, ou dans un autre ton ; la partition est écrite dans ce ton. Un BOUNCE les suit ; un MIDI
    lié à un enregistrement garde le tempo du fichier. Ils sont aussi dans la fenêtre du **BOUNCE** et au **clic droit
    sur PLAY** (« Transpose, tempo and velocity of the MIDI player... »). Non retenus à la fermeture de PianoToLife.
  - **VEL +/-** (11.9.1 ; -40 à +40, double-clic : 0) : un décalage de vélocité, ajouté à chaque note envoyée par le
    lecteur MIDI (jamais sous 1 ni au-dessus de 127). Pour une prise enregistrée trop doucement ou trop fort sur un
    autre clavier. Le fichier n'est pas modifié ; le clavier que vous jouez n'est pas touché. Les couleurs VELOCITY,
    un BOUNCE et le son de SCORE VIDEO le suivent. Aussi dans la fenêtre du BOUNCE (par pas de 5) et au clic droit sur
    PLAY ; non retenu à la fermeture de PianoToLife.
- **MAGIC VIEW (le lecteur média)** :
  - **IMPROVE WITH SCORE** (piano, ou piano + voix ; visible une fois la première analyse faite) : la partition du
    morceau. Le piano est alors dessiné comme il est écrit, gravé sur papier, calé sur l'enregistrement. Une chanson
    écrite une fois et jouée plusieurs fois (reprises, couplets) est suivie aussi : la place de chaque mesure de
    l'enregistrement est trouvée dans la partition d'après les notes, les signes de reprise et les paroles calées ; là
    où rien n'est sûr, la mesure reste vide. Depuis la 11.9.8, dans les vues **ALL**, toutes les
    parties sont écrites sur les mesures de la partition, avec ses numéros de mesure au-dessus ; la mesure choisie dans le menu ne compte
    alors pas. Les numéros reviennent en arrière quand le pianiste joue une reprise. Le piano suit TRANSPOSE et se déplace à la souris. La
    partition est gardée pour chaque morceau (11.9.8) ; **Back to the notes read**, dans le menu du bouton, la retire.
    Aussi dans la 11.9.8 : les accords répétés plusieurs fois et les longs trilles ne décalent plus la partition ; une reprise jouée mais
    pas écrite est trouvée ; les mesures d'orchestre seul avant le piano défilent ; un piano écrit en deux instruments, un par main, est lu.
    Une cadence ou des ornements ajoutés peuvent encore décaler quelques mesures. L'arrangement d'un recueil
    diffère souvent du disque : l'harmonie et la forme sont celles de la partition, pas chaque note.
  - **PIANO SOLO** : cliquez PIANO quand le morceau n'est pas séparé - un enregistrement de piano seul est lu tel quel.
  - **Les paroles sous la voix** (11.9.2) : quand le morceau a ses paroles (LYRICS), chaque mot est montré à l'instant où il
    est chanté, le mot en cours en rouge - sous VOICE dans **ALL** et **ALL 2**, sous les portées dans VOICE avec STAFF (pas
    dans ALL 3 ni ALL 4, où la voix partage ses portées). Ce sont les mots du karaoké, avec les corrections de LYRICS EDIT
    et OFFSET ; un mot chanté sur plusieurs notes est écrit sous la première. À l'écran seulement : jamais dans EXPORT.
- **BOUNCE** : ses réglages d'abord (format, résolution, fréquence, vitesse, niveau, transposition, tempo, vélocité), puis le
  fichier.

### Aussi dans la 11.9.0

- **STEMS sur les sources compressées** : quand l'aigu d'une source est coupé (une vidéo en streaming, un faible
  débit), l'aigu manquant est rempli avant la séparation et retiré après (« Preparing the piece... ») : la batterie est
  séparée comme sur une bonne source. Une source sans perte n'est pas touchée. Le fichier heads.txt du dossier des stems
  le dit (`fill: 15569 Hz` ou `fill: none`), avec le modèle, le programme et la version qui ont fait les stems.
- **REDO STEMS** : des stems faits par une version plus ancienne ou un autre modèle - STEMS READY devient REDO STEMS
  (ambre), avec une ligne grise qui explique. Proposé, jamais imposé ; les paroles sont gardées. Clic droit sur STEMS
  READY : le dossier des stems (avec KEEP STEMS), REDO STEMS...
- **XCOLOR** (sampler) : les deux couches ne jouent ensemble que pendant l'attaque (une demi-seconde), puis la plus
  forte porte la note seule : les notes longues ne tremblent plus.

### La barre des menus du Mac (11.7.6)

**PianoToLife > Settings...** (Cmd+,) : les réglages audio et MIDI. **PianoToLife > Gather windows on main screen** et le
menu **Window** (**Gather windows on main screen**, **Move windows to screen n**) : toutes les fenêtres de PianoToLife
ramenées sur cet écran - pour une fenêtre ouverte sur un écran que vous ne voyez pas (un écran virtuel ou débranché). Sur
Windows : Win + Maj + flèche.

### LIGHTS : la lumière en rythme avec la musique (11.4.5)

Le morceau qui joue pilote un logiciel de lumière (logiciel DMX comme SoundSwitch) en MIDI, sur le canal 1 :
- **L'horloge** (MIDI clock, 24 par temps, Start / Stop) : les boucles et effets du logiciel de lumière suivent le tempo.
- **BEAT** : une note à chaque temps - C1 (36), C#1 (37) au premier temps d'une mesure.
- **CHORDS** : une note à chaque changement d'accord - 48 + sa fondamentale (C3 = Do ... B3 = Si). Donnez à chaque
  fondamentale sa propre scène.
- **DIVIDE 1 · /2 · /4** : chaque temps / accord, ou un sur 2 ou sur 4 - l'horloge aussi (/2 : le logiciel voit la
  moitié du tempo).
- **D'où viennent les temps** : les mesures du fichier MIDI (lecteur MIDI) ou la grille de CHORDS (lecteur MEDIA ;
  LIGHTS demande l'analyse lui-même). Pas encore de grille : rien n'est envoyé, l'infobulle dit pourquoi.
- **Le bouton LIGHTS** : dans la barre du lecteur MIDI (à côté de METRO) et dans la ligne du haut du lecteur MEDIA (à
  côté de CHORDS). Clic : allumé / éteint. Clic droit : **OUT** (le port), **SEND** (BEAT / CHORDS / BOTH),
  **DIVIDE**, **MIDI PAD / CONTROLLER**. Tout est retenu.
- **Mac** : PianoToLife crée son propre port, **« PianoToLife Lights »**, au lancement - choisissez-le dans le logiciel
  de lumière (SoundSwitch : MIDI Sync In). Il reste ouvert tant que PianoToLife tourne : LIGHTS éteint arrête seulement
  l'envoi (Stop).
- **Windows** : il faut un port MIDI loopback entre les deux logiciels (loopMIDI, ou les ports loopback de Windows 11),
  ou un port MIDI du logiciel de lumière lui-même : choisissez-le dans OUT. Le port choisi absent : le port de
  PianoToLife à la place (Mac), et le port choisi réessayé toutes les 3 s.
- **Par un pad** (MIDI PAD / CONTROLLER) : LEARN d'une note ou d'un CC pour LIGHTS ON / OFF, DIVIDE 1, /2, /4, SEND
  BEAT, CHORDS, BOTH. La note du pad est retirée (jamais jouée ni enregistrée). DIVIDE au pad change au temps suivant.
- Seul ce que LIGHTS fabrique est envoyé - jamais les notes que vous jouez au piano.

**Un show en quelques minutes** (SoundSwitch) : prenez « PianoToLife Lights » comme entrée de synchro MIDI ; SEND :
BOTH ; associez les notes 48-59 (les fondamentales des accords) à des scènes ou des boucles ; un pad pour /2 ou /4
(couplets : boucles plus calmes) et un pour 1 (refrains) ; un pad LIGHTS ON / OFF pour une ballade calme.

**LIGHTS FAST** (11.6.0, clic droit sur LIGHTS > FAST (strobe)) : un stroboscope sur les **transitions vers une nouvelle
partie** du morceau (lecteur média) : une note tenue du fill (ou 2 temps avant) jusqu'au premier temps de la nouvelle
partie, trouvée d'après les attaques de CHORDS et la montée du niveau, au moins 4 mesures d'écart, rien dans les 8
dernières secondes. **ON** ; **SENSITIVITY** de 1 (seulement les 2 ou 3 grandes transitions) à 10 (chaque fin de phrase
marquée) - les passages s'affichent en orange sur la barre du lecteur média. La note (40, E1, canal 1) part sur **FAST
OUT**, son propre port (« PianoToLife Strobe » sur Mac ; Windows : le OUT de LIGHTS, ou un autre port loopback) : assignez-y
votre strobe - l'horloge, BEAT et CHORDS restent sur le port de LIGHTS. Dans le logiciel de lumière, mettez le strobe en
**PRESS** (allumé tant que la note est tenue) ; **TEST** envoie la note 1 s (arrêtez d'abord le lecteur) pour l'assigner.
Le strobe s'éteint à chaque morceau chargé, à sa fin, à une pause, un saut, OFF. Un pad : MIDI PAD / CONTROLLER > FAST
(strobe) ON / OFF.

**LIGHTS, 11.7.6** (clic droit sur LIGHTS) :
- **ADVANCE** (0 à 150 ms, 20 par défaut) : tout ce qu'envoie LIGHTS d'autant plus tôt - l'horloge, les notes, FAST,
  INTENSITY, RATE - pour compenser le retard propre de l'installation (interface DMX, projecteurs).
- **INTENSITY** : un CC (16, canal 1, sur le port de LIGHTS) qui suit le niveau de la musique temps par temps dans le
  morceau, de **FLOOR** (30 %) à 127 - assignez-le au niveau général de vos lumières. **TEST** envoie une rampe de 4 s
  pour l'apprendre. Lecteur média seulement.
- **FAST** seulement avant une vraie montée du niveau (sensibilité 1 : +4 dB ... 10 : +0,5 dB), et dure de 1 à 4 temps
  au hasard (plus long pour une plus grande montée), parfois un temps dans la nouvelle partie.
- **FAST - RATE** : un CC (17, canal 1, sur FAST OUT) pour la vitesse du strobe pendant chaque passage : **ATTACKS**
  (les coups du batteur temps par temps) ou **RAMP** (de plus en plus vite jusqu'à la nouvelle partie), de **MIN**
  (30 %) à **MAX** (100 %) ; **TEST**.
- **CHORD COLOURS** : **ROOT** (48 + la fondamentale, comme avant) ou **WARM / COLD** - accords majeurs 60 / 62 / 64
  (rouge, orange, jaune), mineurs 61 / 63 / 65 (bleu, cyan, indigo), la fondamentale choisissant l'une des trois ; les
  autres (dim, aug, sus, 5...) 66 (magenta). **LEARN** : une fenêtre de 7 boutons dans leurs couleurs, chacun envoie sa
  note une fois (clic droit sur la couleur dans le logiciel de lumière, puis son bouton). WARM / COLD envoie chaque
  accord quel que soit DIVIDE. Lecteur média et CHORDS LIVE.

**Les boutons du lecteur MEDIA par un pad** (11.4.5) : clic droit sur PLAY, STOP, précédent, suivant, LOOP, les boutons
MUTE et SOLO (11.7.0 : BASS, PIANO, VOICE, OTHER ; 11.7.6 : DRUMS) > MIDI PAD : LEARN (le bouton clignote ; frappez le pad) ou forget. Une frappe appuie sur le
bouton. Marche avec le contrôleur choisi dans PADS, ou un activé dans les réglages MIDI.

**11.4.7 — un pad garde sa source** : le contrôleur choisi dans PADS, ou le canal d'une entrée MIDI ; seule cette
source est retirée, donc les touches du clavier qui joue le piano le jouent toujours. Préférez un pad du contrôleur
PADS, ou un pad sur un autre canal MIDI : un LEARN d'une touche du clavier est signalé (« Forget it » / « Keep it »).
Les menus montrent la source (« note F1 (PADS controller) », « (ch 10) »). Les pads appris en 11.4.5 / 11.4.6 ne
répondent plus qu'au contrôleur PADS.

## 13. CPU et performances

La charge CPU affichée par votre DAW **inclut le piano hébergé**. Le cas le plus lourd est un long glissando pédale
enfoncée (des centaines de partiels qui sonnent). Ce qui compte, c'est **aucun craquement ni message de surcharge**.
Si vous entendez des craquements : augmentez la taille du buffer, activez **Enable Multicore Processing**, puis baissez
**Max Free Strings (CPU)**. Si votre DAW se fige (Windows), décochez **Enable Multicore Processing** et indiquez-moi
votre DAW, sa version et votre processeur. En mode SAMPLER, voir aussi les réglages de streaming dans MIX
([Manuel du sampler](MANUEL_SAMPLER.md#8-la-fenêtre-mix--micros-et-streaming)).
REP et SOFT / HARD TIMBRE ajoutent quelques filtres par voix en mode SAMPLER : un petit coût (quelques %).

**Standalone, la taille du buffer** (11.9.3) : elle est gardée pour chaque carte son. Une carte utilisée pour la première fois
démarre à 256 échantillons (512 à 88,2 / 96 kHz), ou à la taille la plus proche qu'elle propose ; changez-la dans Options >
Audio settings, PianoToLife la retrouve chaque fois que cette carte revient.

---

## 14. Dépannage

| Problème | Solution |
|---|---|
| La résonance est faible ou sonne faux | Capturez un Piano Model de *ce* piano ; vérifiez que la résonance et les effets du piano sont coupés |
| La résonance sonne en double ou figée | Coupez les échantillons de sustain / pédale enfoncée et la résonance du piano (ou passez en Host Sustain) |
| Bruits de relâchement au mauvais moment | En Host Sustain, coupez les bruits de touche / de relâchement du piano |
| Des notes traînent après un relâchement lent | Keyboard Note-Off Floor (16 = le plus sûr) ; vérifiez le mode de clavier dans le moniteur MIDI |
| Une touche silencieuse joue | Liste Silent Key ; vérifiez les vélocités dans le moniteur MIDI |
| Saturation | LEVEL TEST ; Output Ceiling ; baissez le volume du piano |
| Craquements | Voir CPU et performances |
| La fenêtre dépasse de l'écran, barre de titre inaccessible (Windows) | Choisissez une taille plus petite (80 %, ou 50 % avec la mise à l'échelle à 175 %) ; la 10.9.8 le fait au démarrage et garde la barre de titre dans l'écran. Avant la 10.9.8 : Alt + Espace, Déplacer, flèches |

Un clavier ou un piano qui se comporte à sa façon ? Contactez-moi à
[pianotolife@outlook.com](mailto:pianotolife@outlook.com) avec une explication (un export du moniteur MIDI est
idéal).
