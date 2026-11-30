# Devoir maison : trop fidèle pour être humain

BTS CIEL 1 · Physique · Chapitre 2 : mesures et incertitudes

> Devoir à faire à la maison, à rendre à la date indiquée par le formateur · Calculatrice autorisée (son mode statistique vous fera gagner du temps) · Vous pouvez chercher à plusieurs, mais la rédaction doit être personnelle.
>
> Les trois parties notées (A, B et C) sont **indépendantes** : chacune redonne les données et les résultats des parties précédentes dont elle a besoin. Dans chaque partie, les questions vont du plus simple au plus difficile. La dernière partie, « Défi », est **facultative** : elle rapporte des points de bonus (note plafonnée à 20).
>
> Un résultat de mesure s'écrit avec son incertitude élargie et son unité, l'incertitude étant arrondie à 1 chiffre significatif (exceptionnellement 2).
>
> Les durées, les fréquences et les caractéristiques des matériels sont des **ordres de grandeur réalistes**. Le studio Hexalis Games, le jeu *Nova Arena* et les joueurs cités sont fictifs.

| Partie | Contenu | Points | Temps conseillé |
|---|---|---|---|
| A | Mesurer un réflexe humain : valeur aberrante, moyenne, écart-type, incertitude de type A | 6 | 25 min |
| B | Ce que le serveur mesure vraiment : résolution, erreur systématique, incertitudes de type B (document en anglais) | 7 | 30 min |
| C | Le cas Kr4ken : trop rapide ou trop régulier ? | 7 | 30 min |
| | **Total** | **20** | **1 h 25 + relecture** |
| Défi | Le tricheur contre-attaque (facultatif) | +2 (bonus) | environ 20 min |

## Rappel de formules

> Comme à l'épreuve du BTS, les formules sont **données** : inutile de les apprendre par cœur. Ce qui est évalué, c'est votre capacité à **choisir la bonne formule**, à **identifier chaque grandeur**, à **convertir les unités** avant le calcul et à **interpréter** le résultat.

| Notion | Formule |
|---|---|
| Moyenne de $n$ mesures | $\bar{t} = \dfrac{t_1 + t_2 + \dots + t_n}{n}$ |
| Écart-type de la série (noté $\sigma$ dans le cours) | $s = \sqrt{\dfrac{(t_1 - \bar{t})^2 + (t_2 - \bar{t})^2 + \dots + (t_n - \bar{t})^2}{n - 1}}$ |
| Incertitude-type de type A (dispersion des mesures) | $u_A = \dfrac{s}{\sqrt{n}}$ |
| Type B : appareil numérique de résolution $\delta$ | $u_B = \dfrac{\delta}{\sqrt{12}}$ |
| Type B : grandeur comprise entre $x_0 - a$ et $x_0 + a$ (tolérance, précision constructeur) | $u_B = \dfrac{a}{\sqrt{3}}$ |
| Composition de deux incertitudes indépendantes | $u = \sqrt{u_A^2 + u_B^2}$ |
| Somme ou différence de plusieurs grandeurs, par exemple $z = x - y - w$ | $u(z) = \sqrt{u(x)^2 + u(y)^2 + u(w)^2}$ (un carré par grandeur, et les carrés s'ajoutent toujours) |
| Incertitude élargie (niveau de confiance 95 %) | $U = 2 \times u$ ; résultat : $t = \bar{t} \pm U$, soit l'intervalle $[\bar{t} - U\ ;\ \bar{t} + U]$ |
| Compatibilité avec une valeur de référence $t_{réf}$ | compatible si $\lvert \bar{t} - t_{réf} \rvert \leq U$ |
| Durée d'un événement qui se répète $f$ fois par seconde | $\delta = \dfrac{1}{f}$ |

*Données : $\sqrt{3} \approx 1{,}73$ ; $\sqrt{10} \approx 3{,}16$ ; $\sqrt{12} \approx 3{,}46$.*

| Préfixe ou unité | Signification | Exemple utile ici |
|---|---|---|
| m (milli) | $10^{-3}$ | 1 ms $= 10^{-3}$ s $= 0{,}001$ s, donc 1 s $= 1\,000$ ms |
| k (kilo) | $10^{3}$ | 1 kHz $= 1\,000$ Hz |
| Hz (hertz) | nombre de fois par seconde | 64 Hz : 64 fois par seconde |

---

## Mise en situation

*Nova Arena* est un jeu de tir en ligne compétitif : à chaque victoire, les joueurs montent au classement. Depuis une semaine, un joueur nommé **Kr4ken** gagne presque tous ses duels et a gagné 3 000 places. Ses adversaires le signalent : « il tire à l'instant même où on apparaît ». L'équipe soupçonne un **triggerbot**, un logiciel de triche qui surveille l'image du jeu et déclenche le tir tout seul dès qu'un adversaire passe sous le viseur.

Vous êtes technicien(ne) stagiaire dans l'équipe anti-triche du studio **Hexalis Games**, une équipe de cybersécurité qui analyse les journaux du serveur (les enregistrements de tout ce qui se passe dans les parties). Bannir un joueur innocent serait une faute grave : on parle de **faux positif**. Laisser un tricheur détruit la confiance de tous les autres joueurs. Votre arme : la physique de la mesure. Vous allez d'abord mesurer un humain (vous-même), puis comprendre ce que le serveur mesure vraiment, avant de juger Kr4ken.

<div style="page-break-after: always;"></div>

## Partie A : Mesurer un réflexe humain (6 points)

*Avant de juger un joueur, il faut savoir à quoi ressemble un humain. Vous jouez donc 11 duels sur le serveur d'entraînement : à chaque duel, un adversaire apparaît à un endroit imprévisible et vous tirez dès que vous le voyez. Pour chaque duel, le serveur enregistre la durée $t$ entre l'instant où l'adversaire devient visible et l'instant où votre tir lui parvient.*

**Document 1 : journal de vos 11 duels d'entraînement**

| Duel | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $t$ (ms) | 297 | 266 | 313 | 281 | 328 | 297 | 250 | 313 | 281 | 344 | 516 |

Le jeu mesure aussi en permanence le **ping** : c'est la durée d'un aller-retour d'un message entre votre PC et le serveur (on parle aussi de latence réseau, une latence étant un retard). Plus le ping est faible, plus la connexion est réactive.

<p align="center"><img src="figures/dm_bts1_ch2_01_duels_et_ping.svg" width="600" alt="Figure 1 : durée t mesurée par le serveur et ping, pour chacun des 11 duels d'entraînement"/></p>

<p align="center"><em>Figure 1 : durée t mesurée par le serveur (en haut) et ping mesuré par le jeu (en bas), pour chacun des 11 duels.</em></p>

**A1.** Lire sur la figure 1 :

a) le numéro du duel dont la durée $t$ est très différente des autres, et la valeur de $t$ pour ce duel ;

b) la valeur du ping pendant ce duel, et sa valeur approximative pendant les autres duels.

**A2.** Calculer la durée moyenne $\bar{t}$ des duels 1 à 10.

**A3.** Une **valeur aberrante** est une mesure très éloignée des autres, souvent causée par un incident pendant la mesure.

a) Calculer de combien la durée du duel 11 dépasse la moyenne $\bar{t}$, puis de combien le ping du duel 11 dépasse le ping habituel (prendre 38 ms).

b) Votre réflexe a-t-il été plus lent au duel 11 ? Décider s'il faut garder ce duel dans la série, et justifier en une phrase.

> **Méthode.** Pour calculer une moyenne et un écart-type à la calculatrice : passer en mode statistique (menu STAT ou Statistiques), saisir les valeurs dans une liste, puis lancer le calcul des statistiques à une variable. La calculatrice affiche la moyenne et deux écarts-types : prendre celui qui divise par $n - 1$, noté $s_x$, $S_x$ ou $s$ selon le modèle (et non $\sigma_x$ ou $\sigma$, qui divise par $n$).

**A4.** À l'aide de la calculatrice, déterminer l'écart-type $s$ des durées des duels 1 à 10. Vérifier qu'on trouve $s \approx 28{,}6$ ms. Que traduit cet écart-type, en une phrase ?

**A5.** Calculer l'incertitude-type de type A, $u_A$, sur la durée moyenne.

> **Méthode.** Pour écrire un résultat de mesure :
> 1. calculer l'incertitude élargie $U = 2 \times u$ ;
> 2. arrondir $U$ à 1 chiffre significatif (exceptionnellement 2) ;
> 3. arrondir la moyenne au même rang que le dernier chiffre de $U$ ;
> 4. écrire $t = (\bar{t} \pm U)$ suivi de l'unité.
>
> *Exemple : $\bar{t} = 1\,234{,}56$ ms et $U = 37{,}2$ ms donnent $t = (1\,230 \pm 40)$ ms.*

**A6.** En ne tenant compte que de la dispersion des mesures, calculer l'incertitude élargie $U$, puis écrire correctement le résultat de la mesure de $t$.

<div style="page-break-after: always;"></div>

## Partie B : Ce que le serveur mesure vraiment (7 points)

*La durée $t$ enregistrée par le serveur n'est pas votre temps de réaction : elle contient aussi des retards techniques, et le serveur ne « voit » le temps que par petits paquets. Résultats utiles de la partie A, pour les duels 1 à 10 : valeurs de $t$ : 297, 266, 313, 281, 328, 297, 250, 313, 281 et 344 ms ; moyenne $\bar{t} = 297$ ms ; incertitude-type de type A $u_A \approx 9{,}0$ ms. Pendant ces duels, votre ping est resté compris entre 36 ms et 40 ms, et vous jouiez sur un écran 144 Hz.*

**Document 2 : de l'apparition de l'adversaire à l'arrivée du tir**

<p align="center"><img src="figures/dm_bts1_ch2_02_chaine_des_retards.svg" width="600" alt="Figure 2 : décomposition de la durée t mesurée par le serveur et horloge du serveur à 64 ticks par seconde"/></p>

<p align="center"><em>Figure 2 : en haut, les quatre étapes contenues dans la durée t ; en bas, l'horloge du serveur, qui ne repère les instants qu'aux ticks (traits orange).</em></p>

- Un serveur de jeu ne calcule pas la partie en continu : il la met à jour à intervalles réguliers, un peu comme les images d'un film. Chaque mise à jour s'appelle un **tick**. Le serveur ne connaît donc les instants qu'au tick près : la durée d'un tick est la **résolution** de sa mesure du temps, comme le dernier chiffre affiché par un multimètre.
- La **latence d'affichage** $t_{aff}$ est la durée entre l'arrivée de l'information sur le PC et l'apparition de l'adversaire à l'écran (calcul de l'image, puis affichage par l'écran).
- Le **temps de réaction** $t_{réac}$ est la durée entre l'apparition de l'adversaire à l'écran et le clic : c'est la seule durée qui dépend du joueur. La souris, interrogée 1 000 fois par seconde, n'ajoute qu'un retard négligeable.

**Document 3 : extrait de la documentation technique de *Nova Arena* (en anglais)**

> **Server and hardware notes**
>
> - Training and ranked servers run at a tick rate of 64 Hz: the game state is updated, and player inputs are processed, once per tick.
> - Every event (enemy becomes visible, shot received) is time-stamped with the tick in which it is processed. Durations are then converted into milliseconds and rounded to the nearest millisecond.
> - The ping displayed in game is the round-trip time between the player's computer and the server.
> - Display latency, from data received by the computer to image on screen: 144 Hz monitor, 10 ms to 22 ms; 240 Hz monitor with high-end computer, 6 ms to 14 ms.
>
> *Vocabulaire : training : entraînement ; ranked : classé ; tick rate : fréquence des ticks ; game state : état de la partie ; input : commande du joueur ; to process : traiter ; time-stamped : horodaté (repéré dans le temps) ; round-trip time : durée d'un aller-retour ; to round : arrondir ; display : affichage ; high-end : haut de gamme.*

**B1.** À l'aide de la figure 2, citer dans l'ordre les quatre étapes qui composent la durée $t$. Expliquer pourquoi le ping y figure en entier, et non sa moitié. On admet alors que :

$$t = \text{ping} + t_{aff} + t_{réac}$$

**B2.** a) À l'aide du document 3, calculer la durée $\delta$ d'un tick, en ms. Vérifier sur la figure 2.

b) Ranger les dix valeurs de $t$ dans l'ordre croissant. De combien diffèrent deux valeurs différentes qui se suivent ? Expliquer ce résultat à l'aide du document 3.

**B3.** a) Calculer l'incertitude-type de type B due à la résolution du serveur, $u_{tick}$. Vérifier qu'on trouve environ 4,5 ms.

b) Composer $u_A$ et $u_{tick}$ pour obtenir l'incertitude-type $u(\bar{t})$ sur la durée moyenne mesurée.

> **Méthode.** Quand une grandeur est seulement connue comme « comprise entre $x_{min}$ et $x_{max}$ », on prend pour valeur sa valeur centrale $x_0 = \dfrac{x_{min} + x_{max}}{2}$ et pour demi-étendue $a = \dfrac{x_{max} - x_{min}}{2}$. Son incertitude-type vaut alors $u = \dfrac{a}{\sqrt{3}}$.

**B4.** À l'aide de la méthode ci-dessus, déterminer la valeur centrale et l'incertitude-type :

a) de votre ping ;

b) de votre latence d'affichage (document 3).

**B5.** a) Calculer votre temps de réaction $t_{réac}$ à partir de la durée moyenne $\bar{t}$ et des valeurs centrales trouvées en B4.

b) Le ping et la latence d'affichage allongent **toutes** les mesures, toujours dans le même sens : c'est une **erreur systématique**. Si on oubliait de les retirer, de combien se tromperait-on sur le temps de réaction, et dans quel sens ? La mesure serait-elle juste ? fidèle ?

**B6.** a) Calculer l'incertitude-type $u(t_{réac})$ en composant $u(\bar{t})$, $u(\text{ping})$ et $u(t_{aff})$ avec la formule « somme ou différence ».

b) Calculer l'incertitude élargie et écrire correctement le résultat. Vérifier que $U \approx 22$ ms.

**B7.** Comme sur certains jeux concurrents, les joueurs réclament des serveurs à 128 ticks par seconde « pour que les mesures soient plus précises ». Cela doublerait le coût des serveurs.

a) Quelle est la source d'incertitude qui pèse le plus dans $u(t_{réac})$ ?

b) Calculer la nouvelle incertitude élargie sur $t_{réac}$ avec des serveurs à 128 ticks par seconde (les autres incertitudes ne changent pas).

c) Pour mesurer le temps de réaction moyen d'un joueur, le passage à 128 ticks est-il justifié ? Que proposer de moins coûteux pour réduire l'incertitude ?

<div style="page-break-after: always;"></div>

## Partie C : Le cas Kr4ken (7 points)

*Place au suspect. Résultats utiles des parties A et B : la durée mesurée vaut $t = \text{ping} + t_{aff} + t_{réac}$ ; les serveurs classés fonctionnent à 64 ticks par seconde, d'où une incertitude-type due à la résolution $u_{tick} \approx 4{,}5$ ms ; pour une grandeur connue seulement par un intervalle, on prend sa valeur centrale et $u = \dfrac{a}{\sqrt{3}}$, $a$ étant la demi-étendue ; pour vous : $t_{réac} = (243 \pm 22)$ ms et $s = 28{,}6$ ms.*

**Document 4 : journal de Kr4ken (10 duels classés)**

| Duel | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $t$ (ms) | 172 | 172 | 188 | 172 | 156 | 172 | 172 | 172 | 188 | 172 |

Configuration déclarée par Kr4ken : connexion par fibre optique, ping compris entre 11 ms et 13 ms pendant ces duels ; écran 240 Hz et PC haut de gamme, latence d'affichage comprise entre 6 ms et 14 ms.

**Document 5 : vos duels et ceux de Kr4ken**

<p align="center"><img src="figures/dm_bts1_ch2_03_comparaison_kr4ken.svg" width="600" alt="Figure 3 : durées t mesurées par le serveur pour vos 10 duels et pour les 10 duels de Kr4ken, un point par duel"/></p>

<p align="center"><em>Figure 3 : durées t mesurées par le serveur, un point par duel ; les duels de même durée sont empilés.</em></p>

**Document 6 : repères sur les réflexes humains**

- En athlétisme, lors des grandes compétitions, des capteurs placés dans les starting-blocks mesurent le temps de réaction des sprinteurs : un départ moins de 100 ms (0,100 s) après le coup de pistolet est considéré comme un faux départ, car on estime qu'aucun humain ne peut réagir aussi vite.
- Dans une étude menée sur près de 1 500 adultes, les participants de 18 à 24 ans mettaient en moyenne environ 200 ms (retards du matériel retirés) pour cliquer dès qu'une cible apparaissait sur un écran.
- Statistiques du studio, sur des milliers de joueurs : face à un adversaire qui apparaît à l'écran, le temps de réaction d'un joueur entraîné est le plus souvent compris entre 150 ms et 250 ms ; sur une série de 10 duels, l'écart-type des temps de réaction d'un humain dépasse presque toujours 15 ms, même chez les meilleurs professionnels. La fatigue, l'attention ou la position de l'adversaire font varier les réflexes d'un duel à l'autre.

**C1.** Sur la figure 3 :

a) relever les valeurs prises par la durée $t$ chez Kr4ken, et le nombre de duels pour chacune ;

b) dire quelle série est la plus dispersée. Si l'on considérait chaque joueur comme un « appareil » qui produit des tirs, lequel serait le plus **fidèle** ?

**C2.** Calculer la durée moyenne $\bar{t}$ et l'écart-type $s$ des duels de Kr4ken. Vérifier que $s \approx 9{,}1$ ms.

**C3.** a) Calculer le temps de réaction $t_{réac}$ de Kr4ken, en retirant de $\bar{t}$ les valeurs centrales de son ping et de sa latence d'affichage.

b) En suivant les mêmes étapes que dans la partie B, calculer $u_A$, puis l'incertitude-type $u(t_{réac})$. Écrire le résultat avec son incertitude élargie. Vérifier que $U \approx 12$ ms.

**C4.** Critère de vitesse.

a) Sur un axe gradué de 80 ms à 300 ms, représenter l'intervalle $[t_{réac} - U\ ;\ t_{réac} + U]$ de Kr4ken, le vôtre, la limite de 100 ms et la zone des joueurs entraînés (document 6).

b) Peut-on affirmer que Kr4ken réagit plus vite qu'un humain ? Justifier.

**C5.** Critère de régularité. Comparer l'écart-type de Kr4ken à celui d'un humain (document 6), puis calculer combien de fois il est plus petit que le vôtre. Expliquer pourquoi un triggerbot réglé pour tirer toujours après le même délai donne une série « trop fidèle ».

**C6.** Décision.

a) Faut-il bannir Kr4ken ? Rédiger, en trois ou quatre phrases, la conclusion du rapport d'analyse, en citant les deux critères.

b) Kr4ken conteste : « J'ai la fibre et un écran 240 Hz, c'est pour ça que je suis plus rapide que les autres ! ». Que lui répondre ?

<div style="page-break-after: always;"></div>

## Défi : le tricheur contre-attaque (bonus, +2 points)

*Partie facultative, à aborder une fois les parties A à C terminées.*

Kr4ken a été banni. Une semaine plus tard, le site qui vend le triggerbot annonce une mise à jour « indétectable » : au lieu d'attendre toujours 150 ms avant de tirer, le logiciel attend une durée tirée au hasard entre 150 ms et $(150 + D)$ ms, toutes les durées de cet intervalle ayant la même chance d'être choisies. On dit que le tirage est **uniforme**.

**Document 7 : deux propriétés d'un tirage uniforme**

- L'écart-type d'une durée tirée de façon uniforme dans un intervalle de largeur $D$ vaut $\dfrac{D}{\sqrt{12}}$. C'est la formule de l'incertitude due à la résolution d'un appareil, qui suppose justement que l'erreur est répartie uniformément sur un intervalle de largeur $\delta$.
- La moyenne d'un tel tirage est le milieu de l'intervalle.

<p align="center"><img src="figures/dm_bts1_ch2_04_repartition_humain.svg" width="480" alt="Figure 4 : répartition des temps de réaction corrigés d'un joueur humain sur 500 duels, par tranches de 10 ms"/></p>

<p align="center"><em>Figure 4 : répartition des temps de réaction corrigés d'un joueur humain sur 500 duels.</em></p>

**Défi.** a) Quelle valeur minimale de $D$ le vendeur doit-il choisir pour que son triggerbot passe le critère de régularité de la partie C (écart-type d'au moins 15 ms) ? On néglige les autres causes de dispersion.

b) De combien augmente alors le délai moyen du triggerbot ? Le critère de vitesse permet-il de le démasquer ?

c) Le triggerbot est-il devenu indétectable ? En comparant les temps de réaction qu'il peut produire à la figure 4, proposer au moins un autre indice, mesurable dans les journaux du serveur, qui le trahirait. Justifier.

> **Coup de pouce.** a) Écrire $\dfrac{D}{\sqrt{12}} \geq 15$ ms, puis isoler $D$. c) Sur la figure 4, un humain réagit-il parfois en plus de 300 ms ? Ses temps de réaction sont-ils répartis de la même façon autour du pic, à gauche et à droite ? Entre quelles valeurs extrêmes le triggerbot peut-il réagir, et quelle allure aurait son diagramme sur 500 duels ?

## Sources

- World Athletics, « Book C, C1.1 & C2.1 : Competition Rules and Technical Rules », règle 16.6 des Technical Rules (faux départ signalé par le système d'information de départ quand le temps de réaction est inférieur à 0,100 s), version en vigueur au 1er juillet 2026. <https://worldathletics.org/about-iaaf/documents/book-of-rules>
- Associated Press, « EXPLAINER: Was Eagles' Devon Allen Too Fast For His Own Good? », CBS News Philadelphia, 18 juillet 2022. <https://www.cbsnews.com/amp/philadelphia/news/explainer-eagles-devon-allen-disqualified-hurles-world-championships>
- D. L. Woods, J. M. Wyma, E. W. Yund, T. J. Herron et B. Reed, « Factors influencing the latency of simple reaction time », Frontiers in Human Neuroscience, vol. 9, article 131, 26 mars 2015. <https://pmc.ncbi.nlm.nih.gov/articles/PMC4374455/>
- B. Randall, « VALORANT's 128-Tick Servers », blog technique de Riot Games, 31 août 2020. <https://www.riotgames.com/en/news/valorants-128-tick-servers>
- LeoBiazzi, « SPUNJ begs Valve to allow 128 tick subtick servers in CS2: "I want to play on what's the best" », Dust2.us, 21 mars 2025. <https://www.dust2.us/news/59297/spunj-begs-valve-to-allow-128-tick-subtick-servers-in-cs2-i-want-to-play-on-whats-the-best>

Document 3 : documentation rédigée pour le sujet (le jeu *Nova Arena* est fictif). Les statistiques du studio (document 6) sont elles aussi fictives.
