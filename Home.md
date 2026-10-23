# Attack the Vault : rapport

**Auteur :** Ibrahim Amghar
**Cours :** Embedded Security
**Date :** 2026-10-23

## 1. Introduction et périmètre

La cible (le « coffre ») est un Arduino Uno (ATmega328P) qui cache une keyphrase secrète derrière un
mot de passe de 8 caractères vérifié sur une liaison série (UART). Quand le bon mot de passe est
entré, l'appareil renvoie un salt et un hash SHA3-256, qui servent de preuve d'entrée.

L'objectif était de passer la vérification du mot de passe **sans le connaître à l'avance**, par
analyse par canal auxiliaire plutôt que par force brute. Deux étapes ont été menées entièrement sur
le banc :

1. Attaque primaire : Simple Power Analysis (SPA) sur la comparaison du mot de passe. C'est une
   attaque par observation, et elle a **récupéré le mot de passe en entier**.
2. Une contre-mesure (comparaison à temps constant), implémentée, flashée, puis **démontrée
   efficace** : la fuite exploitée par la SPA disparaît, tandis que le coffre reste fonctionnel pour
   le bon mot de passe.

Au-delà de ces deux étapes, deux autres vecteurs d'attaque sont discutés au niveau conception, en
expliquant comment ils fonctionnent et pourquoi ils réussiraient :

3. Une attaque primaire mise à jour (Correlation Power Analysis, CPA) qui viserait la fuite qui
   survit à la contre-mesure.
4. Une attaque secondaire d'une autre famille : injection de faute par voltage glitch, qui
   contournerait la décision sans le mot de passe.

Le firmware fourni a aussi été analysé statiquement. Lire un binaire fourni est de l'information
gathering, pas une attaque, mais cela mérite d'être rapporté : cela confirme le mot de passe
récupéré et révèle une vraie faiblesse (le secret stocké en clair).

Résumé du résultat :

| Élément | Valeur |
|---|---|
| Mot de passe récupéré | `f7-@Jp0w` |
| Preuve d'entrée | `ACCESS GRANTED` suivi d'un salt et d'un hash SHA3-256 |

Note sur la preuve : le salt (et donc le hash) est régénéré à chaque mise sous tension du coffre,
ce n'est donc pas un secret figé. Valeurs relevées selon les sessions : `404C5371`, `26715064`,
`49527679`. L'asset qui compte vraiment, et que l'attaque récupère, est le mot de passe de 8
caractères.

## 2. Montage et matériel

La cible est l'ATmega328P de l'Arduino Uno, flashé avec le firmware fourni. Pour pouvoir insérer un
shunt dans sa ligne d'alimentation et observer sa consommation, la puce est **sortie de l'Arduino Uno
et montée sur une breadboard**. L'Uno reste utilisé comme **hôte** : il fournit l'horloge 16 MHz (les
broches XTAL1 / XTAL2 de l'ATmega sont reliées au quartz de l'Uno), l'interface USB-série et le reset.
La ChipWhisperer-Nano mesure la consommation de la puce. Comme elle est prévue au départ pour sa
propre cible embarquée (un STM32F0), deux préparations sont nécessaires avant de la brancher sur une
cible externe. Les cavaliers `measure` et `glitch` de cette cible embarquée ont d'abord été
dessoudés, sinon leurs pastilles ajoutent du bruit sur la mesure. Le STM32F0 a ensuite été flashé
avec le firmware [`gpio-tristate`](https://github.com/Ibrahimamg/Embedded_Security_Project/blob/main/firmware/gpio-tristate.c) fourni, qui force ses GPIO en haute impédance pour qu'ils ne pilotent
pas la cible externe pendant les échanges. Ces deux étapes suivent la documentation ChipWhisperer
pour le travail sur cible externe.

Le chemin d'alimentation conditionne la mesure : le rail 5V est alimenté par le 5V de la carte
Arduino, l'AVCC de l'ATmega et la VREF de la Nano (pin 8) sont reliées à ce même rail (la VREF sert de
référence de tension, pas de source), et la VCC de l'ATmega (pin 7) est relue à travers un **shunt**
vers l'entrée MEASURE de la Nano (FIG 1). La chute de tension aux bornes de ce shunt est l'image du courant consommé par la puce, c'est
ce que l'attaque observe. Une ligne de reset (Nano nRST, pin 5, vers le RESET de l'Arduino) permet
à l'outil de redémarrer la cible.

L'interface de mot de passe tourne à 9600 bauds en texte clair (pas le protocole SimpleSerial hex de
la ChipWhisperer). L'appareil affiche `Enter password:` et répond `>> ACCESS DENIED` ou
`>> ACCESS GRANTED`.

Pour le trigger, le firmware met la pin 19 de l'ATmega (D13 / PB5) à 1 juste avant de vérifier le
mot de passe. Cette ligne est reliée à l'entrée trigger (pin 16) de la ChipWhisperer-Nano, de sorte
que chaque capture est alignée sur le début de la comparaison. Armer le scope sans envoyer de mot de
passe provoque un timeout de la capture, ce qui confirme que la capture est bien déclenchée par le
trigger et non par un délai fixe.

Ce même trigger rend l'attaque secondaire réaliste, car il donne une référence temporelle précise
pour placer un glitch. Le glitch utilise le circuit crowbar **intégré à la ChipWhisperer-Nano** : un
transistor (DMN3200U) interne à la Nano court-circuite brièvement vers la masse la ligne reliée au 5V
de la cible, ce qui fait momentanément dérailler le processeur. Côté câblage, il suffit donc de
relier la sortie glitch de la Nano au 5V de la cible, sans transistor externe.

Paramètre de capture dans le notebook final : `scope.adc.samples = 3000`.

Un point pratique : des erreurs USB intermittentes (`LIBUSB_ERROR_PIPE`) pendant les longues
campagnes de capture venaient d'un **hub USB**, pas du code. En branchant la Nano directement sur un
port du PC, les captures sont redevenues stables et l'attaque complète a tourné d'un seul trait.

![FIG 1. Schéma de câblage](images/fig1_cablage.png)

*FIG 1. Montage complet. Le shunt sur la VCC de l'ATmega, lu par la broche MEASURE, est ce qui rend la consommation observable.*

## 3. Assets et objectif de sécurité

| Asset | Type | Objectif de sécurité |
|---|---|---|
| Keyphrase secrète | Asset principal | Confidentialité : accessible uniquement avec le bon mot de passe |
| Mot de passe (8 car.) | Gardien | Doit résister au brute-force et à la récupération par canal auxiliaire |
| Image firmware | Support | Ne doit pas divulguer de secret si elle est obtenue |

L'objectif de sécurité est que seule une partie connaissant le mot de passe puisse passer la
vérification et atteindre la section protégée.

## 4. Reconnaissance : trouver l'interface sans le firmware

Avant toute mesure de consommation, l'interface de mot de passe réelle a été localisée en boîte
noire, sans s'appuyer sur le binaire fourni. Cela rend l'attaque autonome : un attaquant externe
commencerait ici.

Les pins série matérielles par défaut (D0 / D1, UART à 115200 bauds) sont un leurre. Elles ne
répondent que `Welcome to the vault. This is not the main entrance.`, ce n'est donc pas l'entrée.

Un analyseur logique a ensuite été placé sur toutes les pins de l'Arduino et sniffé pendant la
frappe. Deux constats :

- La pin D13 passe à 1 exactement quand un mot de passe est vérifié. C'est le trigger (FIG 3).
- Les pins D10 / D11 portent une seconde liaison série cachée (un port SoftwareSerial). En la
  décodant, on retrouve la vraie boucle `Enter password:` / `>> ACCESS DENIED` en texte clair (FIG 2).

Trouver le débit de cette liaison cachée était un petit puzzle en soi. L'UART n'a pas d'horloge
partagée : les deux côtés doivent juste s'accorder sur un débit, et un bit dure 1 / baud. À 115200 un
bit fait environ 8,7 microsecondes ; à 9600 environ 104 microsecondes, soit douze fois plus long,
donc faciles à distinguer. Sur l'analyseur logique, l'impulsion la plus courte (un bit) mesurait
environ 104 microsecondes, ce qui pointe vers 9600 bauds (FIG 2b). Régler le décodeur UART sur 9600 l'a
confirmé : les octets sortent en ASCII lisible, alors qu'un mauvais débit donne du charabia. Un
indice allait dans le même sens : un port SoftwareSerial sur Arduino tourne presque toujours à 9600,
c'était donc le premier débit à essayer.

![FIG 2. Découverte de la porte d'entrée](images/fig2_entree_cachee.png)

*FIG 2. L'entrée réelle n'est pas l'UART par défaut : c'est un port SoftwareSerial caché sur D10/D11 à 9600 bauds, décodé à l'analyseur logique. La même capture montre D13 (le trigger) qui passe à 1 pendant la vérification.*

![FIG 2b. Preuve du débit 9600 bauds](images/fig_baud_104us.png)

*FIG 2b. Un bit dure 104 µs, soit exactement 9600 bauds (1/9600 = 104,17 µs) : la mesure confirme le débit de l'entrée cachée, trouvé à l'origine en comparant la largeur d'un bit à 9600 et à 115200.*

![FIG 3. Le trigger D13](images/fig3_trigger.png)

*FIG 3. Zoom sur le trigger : D13 passe à 1 pendant la vérification, aligné sur l'échange série (envoi sur D10, réponse sur D11).*

## 5. Arbre d'attaque

![FIG 4. Arbre d'attaque](images/fig4_arbre_attaque.png)

*FIG 4. Arbre d'attaque : la SPA (attaque primaire) et le voltage glitch (secondaire) mènent au coffre ; l'analyse statique est de l'information gathering. Les contre-mesures sont annotées sur la branche qu'elles bloquent.*

L'arbre est organisé en quatre zones : Attacker, Identification, Exploitation et Goals (FIG 4).

La branche primaire est l'attaque SPA : câbler le trigger, capturer des traces de consommation en
envoyant des essais, exploiter la comparaison non constante en temps, et récupérer le mot de passe
caractère par caractère. Le mot de passe est ensuite entré sur l'UART pour obtenir `ACCESS GRANTED`
et la preuve.

La branche secondaire est l'injection de faute : le trigger donnant l'instant de la vérification, un
voltage glitch est injecté pour perturber la décision et forcer `ACCESS GRANTED` sans le mot de
passe.

L'analyse statique du firmware est montrée comme une étape d'information gathering qui alimente les
découvertes (elle révèle le mot de passe en clair), pas comme une attaque à part entière. Les
contre-mesures sont annotées sur la branche que chacune bloque (voir section 10).

## 6. Identification des vulnérabilités

**V1, comparaison de mot de passe non constante en temps (exploitée par la SPA).**
La comparaison s'arrête au premier caractère faux (sortie anticipée, comme `strcmp`). Un caractère
correct fait faire à la boucle une itération de plus, visible sur la trace de consommation. Cela
fuit le nombre de caractères corrects en tête et permet une récupération caractère par caractère.
C'est la faiblesse classique d'une comparaison de chaîne brute utilisée comme vérification de mot de
passe.

**V2, aucune protection contre l'injection de faute sur la décision (exploitée par le glitch).**
L'accès est accordé ou refusé par une seule comparaison et un seul branchement, sans redondance, sans
re-vérification et sans détection de glitch. Un voltage glitch bien placé sur ce branchement peut
faire prendre à l'appareil la voie « accordé » même pour un mauvais mot de passe : une instruction
perturbée au bon moment suffit à inverser l'issue.

**V3, secret stocké en clair dans un firmware non protégé (trouvé par information gathering).**
Le mot de passe est une constante de 8 octets en clair dans la section `.data` du firmware (symbole
`_ZL8PASSWORD`, valeur `f7-@Jp0w`). La même section contient aussi la keyphrase secrète en clair
(`Je suis une petite tortue`), alors que le coffre est censé ne la protéger que derrière un hash
salé. Le binaire n'est pas non plus strippé et embarque les symboles de debug, et aucune protection
de readback ni lock bit n'est apparente, ce qui rend les secrets triviaux à lire pour quiconque
obtient l'image.

## 7. Évaluation de sévérité (CVSS v4)

Les vulnérabilités ont été évaluées avec le [calculateur officiel FIRST CVSS v4](https://www.first.org/cvss/calculator/4.0).

**V1, SPA / canal auxiliaire temporel. Score de base : 5,1 (Medium).**
Le score se situe dans la bande Medium. La principale raison pour laquelle il n'est pas plus élevé
est que l'attaque exige un accès physique à l'appareil et un montage de mesure dédié (une sonde de
consommation et un trigger câblé), donc elle ne passe pas à l'échelle sur de nombreuses cibles. Une
fois ce montage en place, l'attaque est fiable. L'impact vient de la divulgation complète du mot de
passe, soit un impact de confidentialité élevé sur le système vulnérable.
Vecteur : [`CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N`](https://www.first.org/cvss/calculator/4.0#CVSS:4.0/AV:P/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N)

**V2, injection de faute sur la décision. Score de base estimé : 5,3 (Medium) (vecteur analysé au
niveau conception, non caractérisé sur le banc).**
Cela exige aussi un accès physique plus du matériel de glitch, et une recherche de paramètres pour
trouver un glitch qui fonctionne, donc la complexité et les exigences de l'attaque sont plus
élevées. Un contournement réussi défait complètement le contrôle d'accès, et un glitch mal réglé peut
faire planter l'appareil.
Vecteur estimé : [`CVSS:4.0/AV:P/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N`](https://www.first.org/cvss/calculator/4.0#CVSS:4.0/AV:P/AC:H/AT:P/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N)

**V3, secret en clair dans un firmware lisible.**
Ce chemin est conditionné par l'accès physique pour lire la flash, il se place donc dans une bande
Medium comparable. Il serait plus sévère si le firmware était distribué, par exemple comme fichier de
mise à jour, ce qui élèverait le vecteur d'attaque.

## 8. Attaque primaire : Simple Power Analysis

### 8.1 Principe de la fuite

Chaque essai de mot de passe déclenche une comparaison qui s'arrête au premier caractère faux. Un
caractère correct fait faire à la boucle une itération de plus, ce qui ajoute une petite bouffée
d'activité, légèrement plus tardive, dans la trace de consommation (FIG 5, FIG 6). En testant chaque caractère
imprimable (ASCII 33 à 126) à chaque position et en gardant celui qui ajoute cette itération
supplémentaire, le mot de passe est reconstruit caractère par caractère. Chaque essai envoyé est
simplement la partie déjà trouvée (le préfixe) suivie du caractère testé, sans complétion à 8
caractères : comme la comparaison part du premier caractère, un essai court suffit à l'exercer
jusqu'à la position visée et à faire apparaître la fuite.

![FIG 5. Anatomie d'une trace](images/fig5_anatomie_trace.png)

*FIG 5. Une trace, trois zones. La fuite se trouve dans la boucle de comparaison, vers l'échantillon 120-132.*

![FIG 6. La fuite à l'œil nu](images/fig6_overlay_f_vs_a.png)

*FIG 6. Un seul caractère correct décale déjà la trace : c'est la fuite que l'attaque exploite.*

Une première observation au niveau protocole confirme la dépendance temporelle, et explique pourquoi
l'analyse de consommation est nécessaire. À l'analyseur logique, le trigger D13 reste haut environ
19 ms pour un mot de passe faux (le coffre répond vite `ACCESS DENIED`) contre environ 181 ms pour le
bon (`ACCESS GRANTED`), soit à peu près dix fois plus longtemps (FIG 6b). Un faux de 8 caractères donne la même
largeur (~19 ms) qu'un faux plus court : la différence n'est donc pas un artefact du contrôle de
longueur, mais bien celle du chemin « accordé », qui calcule le hash SHA3 et renvoie une réponse bien
plus longue. Elle distingue donc « entièrement correct » de « faux », de façon binaire, sans dire quels
caractères sont corrects. La fuite par caractère, elle, ne vaut qu'une itération de boucle (moins d'une microseconde),
bien trop fine pour un analyseur logique à 1 MHz. D'où le passage à la Simple Power Analysis, qui
récupère cette information caractère par caractère : invisible en timing direct, mais présente dans
la consommation.

![FIG 6b. Mot de passe faux (~19 ms)](images/fig_timing_faux.png)
![FIG 6b. Mot de passe correct (~181 ms)](images/fig_timing_juste.png)

*FIG 6b. Largeur du trigger D13 au curseur : ~19 ms sur un mot de passe faux (ACCESS DENIED) contre ~181 ms sur le bon (ACCESS GRANTED). Un bon mot de passe occupe le firmware environ dix fois plus longtemps (hash + réponse longue) : le timing brut distingue déjà correct/faux, mais seulement de façon binaire. La fuite par caractère est trop fine pour l'analyseur logique, d'où le recours à l'analyse de consommation.*

### 8.2 Méthode : la moyenne des 94 candidats

À chaque position, les 94 caractères imprimables sont testés. Sur ces 94, un seul est correct.
L'idée est que la moyenne des 94 traces est dominée par les 93 mauvais : elle représente donc à
elle seule le comportement « faux », sans référence choisie à la main. Chaque candidat est ensuite
comparé à cette moyenne dans la fenêtre de fuite : les 93 mauvais restent proches de la moyenne, et
le bon caractère est l'intrus qui s'en écarte le plus (FIG 7, FIG 8).

Concrètement, pour chaque position (avec la partie du mot de passe déjà trouvée comme préfixe) :

1. Capturer une trace moyennée pour chacun des 94 candidats.
2. Construire la référence comme la moyenne des 94 traces.
3. Scorer chaque candidat par `somme( |trace - moyenne| )` sur la fenêtre de fuite (FIG 9b).
4. Le gagnant est le score le plus élevé (FIG 9). On calcule aussi une marge de confiance, le rapport du
   meilleur score sur le deuxième ; une marge sous environ 1,3 signifie que le résultat est douteux
   (fenêtre à recaler, ou plus de moyennage).

Le seuil de 1,3 n'est pas arbitraire. Sur le firmware durci, où il n'y a plus de fuite à exploiter,
le meilleur candidat ne dépasse jamais environ 1,06 : c'est le plancher de bruit, le niveau d'un
« gagnant » qui n'est que du hasard. À l'inverse, une vraie récupération donne une marge de 3 à 4.
1,3 est donc placé nettement au-dessus de ce plancher (~1,06) et bien en dessous d'un vrai signal :
une position qui passe sous 1,3 est traitée comme non fiable.

Une première version soustrayait deux références fausses choisies à la main ; la moyenne des 94 est
plus propre, puisque la référence sort des données.

![FIG 7. Le bon caractère se détache du peloton](images/fig7_bon_vs_peloton.png)

*FIG 7. Les mauvais caractères forment un paquet ; le bon est l'intrus. C'est ce constat qui justifie la méthode de la moyenne.*

![FIG 8. Référence et écart](images/fig8_moyenne_et_ecart.png)

*FIG 8. À gauche, la trace moyenne des 94 caractères (le comportement « faux ») ; à droite, l'écart à cette moyenne, où `f` décolle et un faux reste plat. La moyenne des 94 candidats sert de référence sans choix arbitraire ; le bon caractère est celui qui s'en écarte le plus.*

![FIG 9. Signature d'une récupération fiable](images/fig9_barres_pos0.png)

*FIG 9. Score des 94 candidats pour la position 0, gagnant en rouge. Un gagnant détaché, un peloton de faux groupés derrière : la signature d'une position récupérée de façon fiable. À comparer plus loin avec la même figure sur firmware durci (FIG 16).*

![FIG 9b. Carte 2D de l'écart à la moyenne (position 0)](images/fig_heatmap_pos0.png)

*FIG 9b. Écart à la moyenne pour chaque candidat (axe vertical, code ASCII) et chaque échantillon (axe horizontal), position 0. La fuite est localisée à la fois dans le temps (la bande verticale vers l'échantillon 120-132) et sur un seul caractère : la ligne du bon caractère « f » s'allume nettement, le reste reste sombre.*

### 8.3 La fenêtre de fuite glisse avec la position

Pour la position suivante, on utilise le mot de passe trouvé jusque-là comme préfixe : il y a donc un
caractère correct de plus avant que la comparaison diverge. L'itération supplémentaire, et donc la
fuite, apparaît un peu plus tard dans la trace, la fenêtre doit donc se décaler vers la droite à
chaque position (FIG 10). Cela a été mesuré, pas deviné : le centre de la divergence avance
linéairement avec la position, avec une pente d'environ 6 échantillons par caractère (ajustement sur
les positions 0 à 4, FIG 11). L'attaque utilise un début de fenêtre `120 + 7 * position` avec une largeur de 12 échantillons,
légèrement au-dessus du pas mesuré, de sorte que la fenêtre de 12 points absorbe quand même la dérive
accumulée sur les 8 positions.

![FIG 10. La fenêtre de fuite glisse](images/fig10_fenetre_glisse.png)

*FIG 10. Overlays empilés (positions 0 à 4) : la divergence bon/faux se décale vers la droite à chaque caractère connu. À chaque caractère trouvé, la comparaison fait un tour de plus avant de diverger : la fuite apparaît plus tard, la fenêtre suit.*

![FIG 11. La fuite est structurelle (ajustement linéaire)](images/fig11_ajustement_lineaire.png)

*FIG 11. Position du centre de divergence en fonction du numéro de caractère, alignée sur une droite (pente ~6 échantillons/caractère). Le décalage n'est pas du hasard : il avance linéairement, ce qui confirme qu'on exploite bien l'itération de comparaison supplémentaire et justifie le pas de 7.*

### 8.4 Combien de traces pour un résultat fiable (le paramètre critique)

La fuite est réelle mais faible : une seule itération de boucle représente peu d'énergie. Si le bruit
résiduel après moyennage est du même ordre que la fuite, le bon caractère et un faux « chanceux » se
retrouvent au coude à coude. Le nombre de moyennes est donc le paramètre décisif, et il a été
caractérisé expérimentalement. En le balayant, on voit la marge de confiance croître avec le
moyennage puis plafonner : en dessous d'environ 12 moyennes, la marge est à la limite du bruit
(autour de 1,0, non fiable), et à partir d'environ 20 à 25, la fuite ressort franchement (marge
autour de 3 à 4, FIG 12). L'attaque utilise 25 moyennes par caractère : assez pour être fiable, sans être
inutilement lente. C'est le compromis entre temps d'attaque et taux de réussite qu'une vraie
évaluation doit faire.

![FIG 12. Combien de traces pour être fiable](images/fig12_marge_vs_nb.png)

*FIG 12 (figure clé). Marge de confiance en fonction du nombre de moyennes `nb`, avec la ligne de seuil de fiabilité. La fuite est faible : en dessous de ~12 moyennes on est dans le bruit (marge ~1), à partir de ~20-25 elle ressort franchement. On retient 25 : le bon compromis fiabilité / durée.*

### 8.5 Résultat et preuve

La méthode récupère les 8 caractères de bout en bout, donnant `f7-@Jp0w`, la même valeur confirmée
plus tard par l'analyse statique. Les marges sont saines à chaque position (première position autour
de 3,3, dernière autour de 16 ; la marge grimpe vers la fin car plus de caractères connus isolent
mieux la fuite finale, FIG 13). Envoyer le mot de passe récupéré renvoie la preuve (FIG 12b) :

```
>> ACCESS GRANTED: running protected section
Here is your salt: 365B7447
Here is your hash: 443FA3F251168F3E8CE4B3B651C82224803D21C2187547CD22C317D0962D6FFB
```

![FIG 12b. Entrée réussie décodée en direct](images/fig_access_granted.png)

*FIG 12b (bonus). Avec le bon mot de passe, l'interface cachée renvoie « ACCESS GRANTED » puis le salt et le hash : l'entrée réussie capturée en direct à l'analyseur logique, indépendamment du notebook.*

Le coffre ne renvoie que le salt et le hash, jamais la keyphrase en clair. Cette keyphrase
(`Je suis une petite tortue`) est récupérée par analyse statique en section 9, où l'on vérifie
qu'elle reproduit exactement le hash ci-dessus via `SHA3-256(salt ‖ keyphrase)`.

![FIG 13. Marges de l'attaque complète](images/fig13_marges_8_positions.png)

*FIG 13. Marge de confiance pour les 8 positions, toutes au-dessus du seuil. Les 8 caractères sortent avec des marges confortables ; l'attaque devient même plus nette vers la fin, car un préfixe plus long isole mieux la fuite.*

**Longueur du mot de passe.** Le notebook fixe 8 caractères à l'avance (énoncé, confirmé par
l'analyse statique), mais l'attaque n'en dépend pas vraiment. Le critère d'arrêt naturel est
l'effondrement des marges : tant qu'il reste un caractère à trouver, une position sort nettement
au-dessus du seuil ; une fois le mot de passe complet, plus aucun candidat ne se détache et
`ACCESS GRANTED` confirme la bonne longueur. Le 8 codé en dur n'est qu'un raccourci.

## 9. Information gathering : analyse statique du firmware

Le firmware fourni est un ELF AVR non strippé, sa structure est donc facile à lire. Le mot de passe
est une constante en clair dans `.data` :

```bash
avr-objdump -s -j .data secure_sketch_v20251015.2.elf | grep 800120
# ... 66 37 2d 40 4a 70 30 77 ...  donne  f 7 - @ J p 0 w
```

C'est de la reconnaissance plutôt qu'une attaque, puisque le binaire a été fourni. C'est tout de
même utile : cela confirme le mot de passe trouvé par SPA, et cela expose la vulnérabilité V3 (un
secret gardé en clair dans une image lisible). Le code SHA3-256 présent dans le binaire sert à
produire le hash de preuve affiché après `ACCESS GRANTED`, pas à la vérification du mot de passe.

La même section `.data` contient aussi la *secret keyphrase* en clair, juste à côté des messages du
coffre :

```bash
avr-objdump -s -j .data secure_sketch_v20251015.2.elf
# a l'adresse 0x8001a1 :  4a 65 20 73 75 69 73 ...  donne  "Je suis une petite tortue"
```

Cette keyphrase n'est jamais renvoyée en clair par le coffre : après `ACCESS GRANTED`, il n'affiche
qu'un salt et le hash SHA3-256 associé. Elle n'est d'ailleurs pas récupérable à partir du couple
(salt, hash) seul : SHA3-256 est une fonction à sens unique (résistante à la préimage), le salt
fourni empêche seulement les tables précalculées, et une phrase de 25 caractères est hors de portée
d'un brute-force. Le découpage caractère par caractère de la SPA ne s'applique pas non plus, car le
hash est calculé d'un bloc sur toute la phrase, avec effet d'avalanche : aucune position ne fuit
individuellement. La seule voie réaliste est donc la lecture du binaire.

On vérifie que la phrase trouvée reproduit bien le hash de preuve. Le coffre calcule
`SHA3-256(salt_brut ‖ keyphrase)`, où `salt_brut` est le salt décodé depuis l'hexadécimal (et non la
chaîne ASCII). Pour la session relevée en section 8.5 (salt `365B7447`) :

```python
import hashlib
keyphrase = "Je suis une petite tortue"
salt = bytes.fromhex("365B7447")
print(hashlib.sha3_256(salt + keyphrase.encode()).hexdigest().upper())
# 443FA3F251168F3E8CE4B3B651C82224803D21C2187547CD22C317D0962D6FFB   (= le hash du coffre)
```

La correspondance confirme à la fois la keyphrase et le schéma de preuve. Elle renforce V3 : le
hachage salé est en soi une bonne pratique, puisqu'il ne doit pas être réversible, mais il ne protège
rien ici tant que la keyphrase et le mot de passe sont stockés en clair dans une image lisible.

Le code source fourni plus tard pour l'étape de durcissement correspond à ceci. La fonction
vulnérable est une comparaison à sortie anticipée, le trigger est posé par `digitalWrite(13, ...)`
autour de l'appel, et le mot de passe est une constante en clair.

## 10. Contre-mesure : comparaison à temps constant (implémentée et démontrée)

### 10.1 Principe et implémentation

L'attaque SPA reposait sur une seule faiblesse : la comparaison sortait au premier caractère faux, le
nombre d'itérations de la boucle dépendait donc du mot de passe. Cette sortie anticipée a été
supprimée. La comparaison durcie ([`secure_sketch_hardened.ino`](https://github.com/Ibrahimamg/Embedded_Security_Project/blob/main/firmware/secure_sketch_hardened.ino)) parcourt toujours les 8 caractères, compte ceux qui sont corrects,
et n'accepte que si les 8 le sont :

```c
bool constant_time_compare(const char *attempt) {
  size_t pass_len = sizeof(PASSWORD) - 1;   // 8
  int nb_corrects = 0;
  for (size_t i = 0; i < pass_len; ++i) {
    if (attempt[i] == PASSWORD[i]) {
      nb_corrects = nb_corrects + 1;
    }
  }
  return (nb_corrects == pass_len);
}
```

Les seuls changements par rapport à l'original sont cette fonction et son appel dans `loop()` ; le
trigger, le hash et les broches sont inchangés. Comme la boucle fait toujours 8 tours, sa durée ne
dépend plus du mot de passe, donc la fuite temporelle exploitée par la SPA disparaît.

Une nuance honnête : cette version contient encore un `if` par caractère, elle est donc constante en
nombre d'itérations mais pas totalement sans branchement. Ce branchement n'est pas ce que la SPA
mesurait. Une version plus stricte supprime le branchement entièrement en accumulant la différence,
par exemple `diff |= attempt[i] ^ PASSWORD[i]` et en testant `diff == 0` à la fin.

### 10.2 Démonstration d'efficacité

Les mêmes captures et la même méthode que l'attaque ont été relancées, en changeant uniquement le
firmware de la cible. Cela garde la comparaison honnête : tout ce qui change est dû à la
contre-mesure, pas à un outil différent.

- Overlay bon / faux (`f` contre `a`) : les deux traces restent superposées, sans divergence vers
  l'échantillon 128 (FIG 14).
- `f` contre plusieurs mauvais caractères (`a`, `4`, `z`, `Q`) : toutes les courbes se confondent,
  rien ne se détache (FIG 15).
- Score des 94 candidats : la marge de confiance tombe à environ 1,06, contre 3,3 sur le firmware
  vulnérable (FIG 16). Le « gagnant » n'est que du bruit, et il change d'une exécution à l'autre.
- Attaque complète sur les 8 positions : les marges restent autour de 1,0 et le mot de passe
  reconstruit est faux (FIG 17).
- Fonctionnalité préservée : le bon mot de passe `f7-@Jp0w` ouvre toujours le coffre et renvoie la
  preuve.

Cela remplit le périmètre attendu : une contre-mesure implémentée, et son efficacité démontrée avec
le même outillage que celui qui a cassé l'original.

![FIG 14. La fuite a disparu](images/fig14_overlay_durci.png)

*FIG 14. Même overlay que FIG 6, mais sur le firmware durci : les deux traces restent superposées, la divergence vers l'échantillon 128 a disparu.*

![FIG 15. Plus aucun caractère ne se détache](images/fig15_aucun_detache.png)

*FIG 15. Firmware durci : `f` superposé à plusieurs faux, toutes les courbes se confondent. Le bon caractère ne se détache plus : il n'y a plus rien à exploiter.*

![FIG 16. Vulnérable, position 0](images/fig9_barres_pos0.png) ![FIG 16. Durci, position 0](images/fig16_barres_durci.png)

*FIG 16. Avant/après, mêmes axes : à gauche le firmware vulnérable (gagnant détaché en rouge, marge x3.3), à droite le firmware durci (aucune barre ne domine, marge x1.06). La comparaison avant/après la plus parlante pour la contre-mesure.*

![FIG 17. L'attaque complète échoue](images/fig17_attaque_echoue.png)

*FIG 17. Firmware durci : marges des 8 positions toutes collées à ~x1.0, mot de passe reconstruit faux. Relancée sur le firmware durci, l'attaque qui réussissait (FIG 13) ne récupère plus rien.*

## 11. Attaque primaire mise à jour : CPA contre la contre-mesure

> Vecteur analysé au niveau conception, non réalisé sur le banc : mécanisme et faisabilité.

La comparaison à temps constant supprime la fuite temporelle, mais pas la fuite d'amplitude
dépendante de la donnée. La consommation d'une comparaison d'octet dépend du poids de Hamming de
`caractère XOR hypothèse`, qui est minimal quand l'hypothèse matche. Comme l'attaquant contrôle
l'entrée, la Correlation Power Analysis (CPA) peut l'exploiter :

1. Capturer des traces en faisant varier l'octet d'une position.
2. Pour chaque hypothèse sur cet octet, corréler la consommation avec le modèle de poids de Hamming.
3. L'hypothèse à la plus forte corrélation est le bon caractère.
4. Recommencer position par position.

Cela montre que la comparaison à temps constant ne ferme pas le canal à elle seule : la fuite
d'amplitude survit, et il faudrait du masquage en plus. Une exploitation complète est bornée par le
rapport signal/bruit, donc par le nombre de traces, pas par la méthode.

## 12. Attaque secondaire : injection de faute (voltage glitch)

> Vecteur analysé au niveau conception, non réalisé sur le banc : mécanisme et faisabilité.

Là où la SPA observe l'appareil, l'injection de faute le perturbe. L'idée est de glitcher la cible
exactement au moment où elle décide entre `ACCESS GRANTED` et `ACCESS DENIED`, de sorte qu'un mauvais
mot de passe soit accepté. C'est une attaque active sur la vulnérabilité V2, menée sur le firmware
original.

La ChipWhisperer-Nano ne fait que du voltage glitching (pas de clock glitch), en utilisant son
crowbar pour court-circuiter brièvement le rail d'alimentation. Les deux paramètres sont la largeur
du glitch (`scope.glitch.repeat`) et le décalage après le trigger (`scope.glitch.ext_offset`), tous
deux par pas d'environ 8,3 nanosecondes. Méthode prévue :

1. Envoyer un mot de passe délibérément faux et utiliser le trigger (pin 19) comme référence
   temporelle.
2. Déclencher un glitch court à un décalage contrôlé après le trigger.
3. Balayer les deux paramètres sur une grille, en répétant chaque point plusieurs fois.
4. Classer chaque essai en refusé, planté ou succès, et chercher `ACCESS GRANTED` sur un mauvais mot
   de passe.

Le résultat attendu est une bande étroite de paramètres qui transforme un mauvais mot de passe en
accès accordé (trop court ne fait rien, trop long fait planter l'appareil), ce qui prouverait que la
décision n'a aucune protection anti-faute.

## 13. Synthèse des contre-mesures

- Contre V1 (timing / SPA) : comparaison à temps constant, implémentée et démontrée en section 10. La
  forme plus stricte sans branchement ferme aussi le branchement par caractère.
- Contre la fuite d'amplitude résiduelle (CPA) : masquer la comparaison, de sorte que la consommation
  ne corrèle plus avec le poids de Hamming de la donnée.
- Contre V2 (injection de faute) : protection anti-faute sur la décision. Options : vérifier le
  résultat deux fois et comparer, ajouter des délais aléatoires pour qu'un glitch ne puisse pas être
  placé précisément, utiliser une valeur « accordé » non triviale au lieu d'un simple booléen, et
  détecter les conditions d'alimentation anormales.
- Contre V3 (secret en clair) : ne jamais stocker le mot de passe en clair ; ne garder qu'un hash
  salé et comparer les hash. Aussi : stripper le binaire, désactiver les symboles de debug, activer
  les lock bits et la protection de readback de l'ATmega, chiffrer la liaison série et signer le
  firmware.

Plusieurs peuvent s'empiler : comparaison à temps constant + masquage + décision redondante +
surveillance d'alimentation ferment les trois familles d'attaque ensemble.

## 14. Reproductibilité

Le dépôt du projet contient deux notebooks. Le [notebook d'attaque SPA](https://github.com/Ibrahimamg/Embedded_Security_Project/blob/main/notebooks/attaque_spa.ipynb) récupère le mot de passe
complet à l'aveugle (`f7-@Jp0w`) et montre la preuve. Le [notebook de contre-mesure](https://github.com/Ibrahimamg/Embedded_Security_Project/blob/main/notebooks/contre_mesure.ipynb) relance les mêmes
captures sur le firmware durci et montre la fuite disparue (marge d'environ 1,06) avec le coffre
toujours fonctionnel.

Mise en place : préparer la Nano pour une cible externe (dessouder les cavaliers `measure` et
`glitch`, flasher [`gpio-tristate`](https://github.com/Ibrahimamg/Embedded_Security_Project/blob/main/firmware/gpio-tristate.c) pour mettre les GPIO du STM32F0 en haute impédance), se connecter à
9600 bauds, régler `scope.adc.samples = 3000`. L'attaque SPA utilise le [firmware original](https://github.com/Ibrahimamg/Embedded_Security_Project/blob/main/firmware/secure_sketch.ino) et la démo de contre-mesure
utilise le [firmware durci](https://github.com/Ibrahimamg/Embedded_Security_Project/blob/main/firmware/secure_sketch_hardened.ino), la cible est donc reflashée entre les deux. Flasher le `.ino` est le plus
simple depuis l'IDE Arduino, qui a besoin de la bibliothèque Crypto de Rhys Weatherley pour le hash.
Si des erreurs USB apparaissent, brancher la Nano directement sur un port du PC plutôt que par un
hub ; un power-cycle complet plus un redémarrage du kernel est le reset fiable si ça persiste.

## 15. Auto-évaluation

Le projet mène une attaque par canal auxiliaire de bout en bout : instrumenter la ChipWhisperer-Nano,
trouver l'interface cachée en boîte noire (analyseur logique, décodage UART, détection du débit via
la largeur d'un bit), et récupérer le mot de passe caractère par caractère par SPA. Il couvre aussi
l'analyse statique de firmware comme reconnaissance, une contre-mesure écrite en C et démontrée
efficace, et l'analyse de deux autres vecteurs (injection de faute et CPA).

Ce qui a bien marché : l'attaque SPA est reproductible avec des marges nettes, et la démarche de
debug a autant appris que le résultat. Comprendre que la fuite est temporelle et non d'amplitude,
que la fenêtre doit glisser avec la position, et que le moyennage est le facteur critique (une marge
limite autour de 1,0 devient un 3 à 4 franc) ont été les tournants. Le diagnostic le plus difficile
n'était pas dans le code : les crashs USB venaient d'un hub.

Limites et honnêteté : l'analyse statique est de la reconnaissance, pas une attaque. La comparaison à
temps constant supprime la fuite SPA mais pas la fuite d'amplitude, donc la CPA reste possible et il
faudrait du masquage en plus. Le glitch et la CPA sont analysés comme vecteurs, pas implémentés en
entier. La Nano ne fait pas de clock glitching, ce qui borne d'emblée certaines attaques par faute.

Ce qui pourrait être amélioré, et pistes : empiler les défenses (temps constant + masquage + décision
redondante + surveillance d'alimentation), et au niveau système chiffrer la liaison série, signer le
firmware, et protéger le binaire pour fermer le chemin de reconnaissance statique.

## 16. Conclusion

L'attaque primaire, Simple Power Analysis sur une comparaison de mot de passe non constante en temps,
a récupéré le mot de passe complet `f7-@Jp0w` et a livré la preuve d'entrée. Une comparaison à temps
constant ferme cette fuite ; elle a été implémentée et démontrée ici avec le même outillage. Le
branchement de décision sans protection anti-faute est la cible de l'attaque secondaire, un voltage
glitch, et la fuite d'amplitude qui survit au temps constant est la cible d'une attaque primaire mise
à jour (CPA). Les trois causes racines (comparaison dépendante de la donnée, décision non protégée, secret en clair
dans une image lisible) se corrigent par le temps constant, le masquage, la protection anti-faute sur
la décision, et un stockage par hash salé avec durcissement du firmware.
