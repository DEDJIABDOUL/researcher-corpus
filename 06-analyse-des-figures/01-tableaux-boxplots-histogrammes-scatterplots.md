# Tableaux, boxplots, histogrammes et scatterplots

## Objectifs d'apprentissage

Savoir lire rapidement et correctement les figures et tableaux statistiques les plus courants de la littérature biomédicale, en identifiant systématiquement ce qu'il faut vérifier en premier et les erreurs d'interprétation fréquentes associées à chaque type de représentation.

## Pourquoi ce concept est important

Les tableaux et figures concentrent une part considérable de l'information d'un article, souvent de façon plus dense et moins filtrée par le choix rédactionnel des auteurs que le texte narratif qui les accompagne. Une lecture rapide et efficace de ces représentations est une compétence directement mobilisée dans la méthode de lecture en plusieurs passes développée dans la partie 01 du corpus.

## Comprendre intuitivement

Chaque type de figure répond à une question de nature différente : un tableau permet une lecture précise de valeurs chiffrées ; un boxplot résume une distribution en mettant l'accent sur sa dispersion et ses valeurs extrêmes ; un histogramme montre la forme complète d'une distribution ; un scatterplot montre la relation entre deux variables continues, observation par observation.

## Définition scientifique

Un boxplot, ou diagramme en boîte, représente la distribution d'une variable continue à travers cinq statistiques clés : le minimum, le premier quartile, la médiane, le troisième quartile et le maximum, généralement en excluant les valeurs aberrantes représentées séparément. Un histogramme représente la distribution d'une variable continue en regroupant les observations en intervalles (*bins*) et en affichant la fréquence ou le nombre d'observations dans chaque intervalle. Un scatterplot, ou nuage de points, représente chaque observation comme un point positionné selon les valeurs de deux variables continues.

## Explication approfondie

### Le tableau 1 des caractéristiques de base

Le tableau 1, déjà évoqué dans la partie 03 du corpus, est généralement le premier tableau d'un article présentant les caractéristiques descriptives de l'échantillon, souvent stratifiées par groupe de comparaison. Sa lecture attentive permet de vérifier la comparabilité initiale des groupes dans une étude observationnelle ou un essai randomisé, et de repérer, dès ce stade, des indices de distribution asymétrique à travers la comparaison entre moyenne et écart-type développée dans la partie 04 du corpus.

### Lecture d'un boxplot

Un boxplot présente, dans l'ordre de lecture recommandé : la position de la médiane (le trait central de la boîte), la largeur de la boîte (l'intervalle interquartile, indiquant la dispersion de la moitié centrale des observations), la longueur des moustaches (*whiskers*, indiquant généralement l'étendue des observations non aberrantes), et la présence de points isolés au-delà des moustaches, représentant les valeurs aberrantes. Comparer deux boxplots entre groupes permet d'apprécier visuellement une différence de position (médiane) et de dispersion, mais ne renseigne pas directement sur la significativité statistique de cette différence, qui doit être évaluée par un test approprié, développé dans la partie 04 du corpus.

### Un piège fréquent : le chevauchement des boîtes

Un chevauchement partiel entre les boîtes de deux groupes comparés dans un boxplot ne signifie pas nécessairement une absence de différence significative, et inversement, une absence de chevauchement ne garantit pas automatiquement une différence significative : cette évaluation visuelle intuitive, bien que fréquemment pratiquée, ne remplace pas un test statistique formel, en particulier parce que la significativité dépend aussi de la taille de l'échantillon, non représentée sur un boxplot simple.

### Lecture d'un histogramme

Un histogramme permet d'évaluer visuellement la forme d'une distribution : sa symétrie ou son asymétrie, son caractère unimodal (un seul pic) ou multimodal (plusieurs pics, pouvant suggérer l'existence de sous-populations distinctes au sein de l'échantillon), et la présence de valeurs extrêmes. Cette évaluation visuelle est directement utile pour juger, comme développé dans la partie 04 du corpus, si l'usage d'un test paramétrique supposant la normalité est raisonnable.

### Lecture d'un scatterplot

Un scatterplot permet d'apprécier visuellement la forme de la relation entre deux variables continues : linéaire ou non linéaire, la force de cette relation à travers la dispersion des points autour d'une tendance générale, et la présence de valeurs aberrantes susceptibles d'influencer fortement une corrélation ou une régression calculée sur ces données. Une droite de régression ajoutée à un scatterplot ne doit être interprétée comme adéquate que si la relation apparaît effectivement approximativement linéaire à l'œil ; une relation manifestement courbe ajustée par une droite constitue un signal d'inadéquation du modèle statistique employé.

### L'importance de vérifier les axes

Un piège fréquent, indépendant du type de figure, concerne l'échelle des axes. Un axe ne débutant pas à zéro pour une variable continue peut exagérer visuellement l'ampleur apparente d'une différence entre groupes ou d'une tendance dans le temps. Un axe en échelle logarithmique, utile pour représenter des données couvrant plusieurs ordres de grandeur, comme c'est fréquemment le cas en génomique, doit être identifié explicitement pour éviter une lecture erronée des distances visuelles entre points comme si l'échelle était linéaire.

## Exemple biomédical

Un article présente un boxplot comparant le niveau d'expression d'un gène entre tissus tumoraux et tissus sains, avec des boîtes qui se chevauchent partiellement mais dont les médianes diffèrent visiblement. Le texte associé rapporte une différence significative avec une valeur p de 0,003, obtenue sur un échantillon de deux cents sujets par groupe. Un lecteur qui se fierait uniquement au chevauchement visuel des boîtes pourrait conclure à tort à une différence peu convaincante, alors que la significativité statistique, dans ce grand échantillon, est parfaitement compatible avec un tel chevauchement partiel, la significativité dépendant conjointement de la différence de médiane et de la taille de l'échantillon, non représentée directement sur le boxplot.

## Comment le reconnaître dans un article

Ces figures apparaissent presque systématiquement dans les Results des articles biomédicaux, isolément ou en panneaux multiples au sein d'une même figure composite.

## Comment détecter les erreurs associées

Vérifier systématiquement si l'échelle des axes est appropriée et clairement indiquée, si une droite de régression ajoutée à un scatterplot est cohérente avec la forme visuelle du nuage de points, et si une conclusion de différence ou d'absence de différence entre groupes s'appuie sur un test statistique formel plutôt que sur la seule impression visuelle d'un boxplot.

## Application pratique

Pour chaque figure rencontrée, identifiez d'abord son type, puis vérifiez systématiquement l'échelle des axes avant d'interpréter les positions et distances représentées, et recherchez le test statistique formel associé plutôt que de vous fier à l'impression visuelle seule.

## Erreurs fréquentes

Juger la significativité d'une différence entre groupes uniquement à partir du chevauchement visuel de boxplots, sans tenir compte de la taille de l'échantillon ni rechercher le résultat du test statistique formel associé.

## Méthode du chercheur expérimenté

Un chercheur expérimenté vérifie systématiquement l'échelle de chaque axe avant d'interpréter une figure, car une échelle tronquée ou logarithmique non signalée est l'un des moyens les plus efficaces, intentionnellement ou non, d'exagérer visuellement l'ampleur apparente d'un résultat.

## Checklist

- [ ] L'échelle de chaque axe débute-t-elle à zéro, ou une échelle tronquée risque-t-elle d'exagérer visuellement une différence ?
- [ ] Une échelle logarithmique est-elle clairement indiquée si elle est employée ?
- [ ] Une conclusion de différence entre groupes s'appuie-t-elle sur un test statistique formel plutôt que sur la seule impression visuelle ?
- [ ] Une droite de régression ajoutée à un scatterplot est-elle cohérente avec la forme visuelle réelle du nuage de points ?

## Ce qu'il faut retenir

Chaque type de figure répond à une question spécifique et comporte ses propres pièges de lecture. L'impression visuelle d'une figure, notamment le chevauchement de boxplots, ne remplace jamais un test statistique formel pour juger de la significativité d'une différence.

## Questions d'auto-évaluation

1. Pourquoi le chevauchement visuel de deux boxplots ne permet-il pas de juger fiablement la significativité statistique d'une différence entre groupes ?
2. Quels éléments un histogramme permet-il d'évaluer qu'un simple boxplot ne montre pas ?
3. Pourquoi une échelle d'axe tronquée, ne débutant pas à zéro, peut-elle induire une lecture erronée d'un graphique ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
