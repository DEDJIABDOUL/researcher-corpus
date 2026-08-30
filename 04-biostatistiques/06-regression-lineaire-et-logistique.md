# Régression linéaire et logistique

## Objectifs d'apprentissage

Comprendre la logique des modèles de régression linéaire et logistique, savoir interpréter correctement leurs coefficients, et savoir reconnaître les conditions d'application de chaque modèle dans un article.

## Pourquoi ce concept est important

La régression est l'outil statistique le plus fréquemment employé pour étudier une association tout en ajustant pour des facteurs de confusion, comme introduit dans la partie 03 du corpus. Une mauvaise interprétation de ses coefficients, en particulier ceux de la régression logistique, est une source d'erreur très répandue en lecture critique de la littérature biomédicale.

## Comprendre intuitivement

La régression modélise la relation entre une variable dépendante (l'outcome) et une ou plusieurs variables indépendantes (l'exposition et les covariables d'ajustement). La régression linéaire s'applique lorsque l'outcome est une variable continue ; la régression logistique s'applique lorsque l'outcome est une variable binaire (présence ou absence d'un événement).

## Définition scientifique

La régression linéaire modélise l'espérance d'une variable dépendante continue comme une fonction linéaire des variables indépendantes. La régression logistique modélise le logarithme du rapport de cotes (log-odds) d'un événement binaire comme une fonction linéaire des variables indépendantes.

## Explication approfondie

### Régression linéaire simple et multiple

Le modèle de régression linéaire s'écrit :

$$y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_k x_k + \varepsilon$$

où y est l'outcome continu, les x sont les variables indépendantes, les β sont les coefficients à estimer, et ε représente l'erreur résiduelle non expliquée par le modèle. Chaque coefficient β s'interprète comme la variation attendue de y pour une augmentation d'une unité de la variable x correspondante, toutes les autres variables du modèle étant maintenues constantes, ce qui correspond précisément à la notion d'ajustement introduite dans la partie 03 du corpus.

### Conditions d'application de la régression linéaire

La régression linéaire classique repose sur plusieurs hypothèses : une relation linéaire entre les variables indépendantes et l'outcome, une indépendance des résidus, une homogénéité de la variance des résidus (homoscédasticité), et une distribution approximativement normale des résidus, particulièrement importante pour la validité des tests d'hypothèses et des intervalles de confiance dans les petits échantillons. La violation de ces hypothèses, notamment une relation non linéaire ou une hétéroscédasticité importante, compromet la validité des coefficients estimés et de leur signification statistique.

### Régression logistique

Le modèle de régression logistique s'écrit :

$$\ln\left(\frac{p}{1-p}\right) = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_k x_k$$

où p est la probabilité de l'événement étudié. Le rapport p/(1-p) est appelé cote (*odds*), et son logarithme est modélisé comme une fonction linéaire des variables indépendantes. L'exponentielle d'un coefficient β, soit exp(β), donne directement l'odds ratio associé à une augmentation d'une unité de la variable correspondante, toutes les autres variables du modèle étant maintenues constantes.

### L'erreur d'interprétation la plus fréquente : odds ratio contre risque relatif

L'odds ratio issu d'une régression logistique n'est pas un risque relatif, et les deux ne coïncident approximativement que lorsque l'événement étudié est rare, conventionnellement en dessous de 10 % de prévalence dans la population étudiée. Lorsque l'événement est fréquent, l'odds ratio peut s'écarter substantiellement du risque relatif, généralement en exagérant l'ampleur apparente de l'association par rapport à ce que suggérerait le risque relatif correspondant. Un lecteur critique vérifie systématiquement la prévalence de l'événement étudié avant d'interpréter intuitivement un odds ratio comme s'il s'agissait directement d'un risque relatif.

### Régression logistique multivariée et ajustement

Comme pour la régression linéaire, chaque coefficient d'une régression logistique multivariée s'interprète toutes les autres variables du modèle étant maintenues constantes, ce qui permet d'estimer l'association entre l'exposition étudiée et l'outcome en tenant compte, dans une certaine mesure, des facteurs de confusion inclus dans le modèle. Cette capacité d'ajustement ne neutralise cependant que les facteurs de confusion effectivement mesurés et inclus dans le modèle ; un facteur de confusion non mesuré (confusion résiduelle) continue de biaiser potentiellement l'estimation, quelle que soit la sophistication du modèle employé.

### Le nombre d'événements par variable

Une règle empirique largement utilisée pour la régression logistique recommande un minimum d'environ dix événements par variable indépendante incluse dans le modèle, afin d'éviter une instabilité des estimations et un risque de surajustement. Un modèle incluant, par exemple, quinze variables indépendantes pour seulement quarante événements observés dans l'échantillon dépasse largement ce repère de prudence et produit des coefficients potentiellement instables et peu fiables.

## Exemple biomédical

Une étude cas-témoins rapporte un odds ratio de 3,2 associant une exposition professionnelle à un risque de maladie pulmonaire, dans un contexte où la maladie touche 30 % de la population étudiée, une prévalence relativement élevée. Un lecteur qui interprète directement cet odds ratio comme un risque relatif de 3,2, c'est-à-dire un risque trois fois plus élevé, surestime probablement l'ampleur réelle de l'association, car l'odds ratio s'écarte du risque relatif de façon substantielle lorsque la prévalence de l'événement est aussi élevée.

## Comment le reconnaître dans un article

Les résultats de régression sont rapportés dans un tableau présentant, pour chaque variable du modèle, un coefficient ou une mesure d'effet exponentiée (odds ratio pour la régression logistique), un intervalle de confiance et une valeur p. La sous-section statistique des Methods précise le type de modèle employé et les variables incluses pour l'ajustement.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'interprétation directe d'un odds ratio comme un risque relatif sans vérification de la prévalence de l'événement, un nombre de variables incluses dans le modèle disproportionné par rapport au nombre d'événements observés, et l'absence de discussion des hypothèses de linéarité pour la régression linéaire.

## Application pratique

Pour tout odds ratio rencontré dans un article, vérifiez la prévalence approximative de l'événement étudié avant de l'interpréter intuitivement comme un risque relatif, et calculez mentalement le ratio entre nombre d'événements et nombre de variables incluses dans tout modèle multivarié.

## Erreurs fréquentes

Assimiler systématiquement odds ratio et risque relatif, une confusion particulièrement fréquente et particulièrement trompeuse lorsque l'événement étudié est fréquent dans la population.

## Méthode du chercheur expérimenté

Un chercheur expérimenté vérifie systématiquement le nombre de variables incluses dans un modèle multivarié par rapport au nombre d'événements ou d'observations disponibles, car ce rapport détermine directement la fiabilité des coefficients estimés, indépendamment de leur significativité statistique apparente.

## Checklist

- [ ] Le type de régression employé correspond-il à la nature de l'outcome (continu pour la linéaire, binaire pour la logistique) ?
- [ ] La prévalence de l'événement a-t-elle été vérifiée avant d'interpréter un odds ratio comme un risque relatif ?
- [ ] Le nombre de variables incluses dans le modèle est-il raisonnable par rapport au nombre d'événements ou d'observations ?
- [ ] Les hypothèses du modèle (linéarité, homoscédasticité pour la régression linéaire) sont-elles mentionnées comme vérifiées ?

## Ce qu'il faut retenir

Un coefficient de régression multivariée s'interprète toutes les autres variables du modèle étant maintenues constantes. Un odds ratio ne coïncide approximativement avec un risque relatif que pour des événements rares ; au-delà, l'écart entre les deux peut devenir substantiel et trompeur si mal interprété.

## Questions d'auto-évaluation

1. Pourquoi un odds ratio peut-il s'écarter fortement d'un risque relatif lorsque l'événement étudié est fréquent ?
2. Que signifie précisément l'interprétation « toutes les autres variables étant maintenues constantes » d'un coefficient de régression multivariée ?
3. Pourquoi un modèle incluant trop de variables par rapport au nombre d'événements observés produit-il des estimations instables ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
