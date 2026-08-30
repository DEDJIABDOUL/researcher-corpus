# Multi-omics et machine learning biomédical

## Objectifs d'apprentissage

Comprendre les principes et les défis spécifiques de l'intégration de données multi-omiques, et connaître les points de vigilance essentiels pour évaluer un modèle de machine learning appliqué à des données biologiques ou cliniques.

## Pourquoi ce concept est important

Les études combinant plusieurs niveaux de données omiques (génomique, transcriptomique, protéomique) et les modèles de machine learning appliqués à des données biomédicales se multiplient rapidement, promettant une compréhension plus complète des mécanismes biologiques et des capacités prédictives accrues. Cette sophistication technique s'accompagne cependant de risques méthodologiques spécifiques, en particulier le risque de surajustement et de fuite de données, déjà introduits dans la partie 05 du corpus, qui prennent une importance accrue dans ces contextes de grande complexité.

## Comprendre intuitivement

Combiner plusieurs types de données omiques permet en principe de capturer une image plus complète d'un système biologique qu'un seul type de données isolé. Le machine learning permet de construire des modèles prédictifs complexes, potentiellement capables de capturer des relations non linéaires entre variables que des méthodes statistiques classiques ne détecteraient pas. Ces deux approches, cependant, multiplient les degrés de liberté analytiques et le risque associé de résultats qui s'avèrent, à l'examen, moins généralisables qu'ils ne le paraissent initialement.

## Définition scientifique

L'intégration multi-omique (*multi-omics integration*) désigne l'analyse combinée de plusieurs types de données omiques mesurées sur les mêmes échantillons, dans le but de capturer des relations entre niveaux biologiques (par exemple entre variants génomiques, expression génique et niveau protéique) que l'analyse isolée de chaque type de données ne révélerait pas. Le machine learning biomédical désigne l'application de méthodes d'apprentissage automatique, supervisées ou non supervisées, à des données biologiques ou cliniques, typiquement à des fins de classification, de prédiction ou de découverte de structure dans les données.

## Explication approfondie

### Approches d'intégration multi-omique

L'intégration multi-omique peut se faire selon différentes stratégies : une intégration précoce, combinant les différents types de données en une seule matrice avant l'analyse, une intégration tardive, analysant séparément chaque type de données puis combinant les résultats, ou une intégration intermédiaire, utilisant des méthodes statistiques ou de machine learning spécifiquement conçues pour modéliser conjointement plusieurs types de données tout en respectant leurs structures propres. Chaque stratégie présente des compromis différents entre complexité computationnelle, interprétabilité des résultats, et capacité à capturer les relations entre niveaux omiques.

### Le défi accru de la dimension en contexte multi-omique

Combiner plusieurs types de données omiques, chacun déjà en situation de grande dimension comme développé dans la partie 03 du corpus, aggrave encore le déséquilibre entre le nombre de variables et le nombre d'échantillons disponibles, un nombre d'échantillons qui reste généralement limité par le coût et la disponibilité des prélèvements biologiques permettant de mesurer simultanément plusieurs niveaux omiques sur les mêmes sujets. Ce déséquilibre accru renforce d'autant plus l'importance de la validation externe et la vigilance envers le surajustement, développés ci-dessous.

### Validation croisée

La validation croisée (*cross-validation*) est une méthode permettant d'estimer la performance d'un modèle prédictif en l'entraînant et en l'évaluant successivement sur différentes partitions des données disponibles, plutôt que sur une seule séparation entre entraînement et test. Bien qu'elle offre une estimation plus stable que l'évaluation sur un seul jeu de test, la validation croisée reste réalisée sur le même ensemble global de données que l'entraînement, et ne remplace donc pas une véritable validation externe sur des données totalement indépendantes, notion développée dans la partie 03 du corpus, particulièrement importante lorsque les données proviennent d'un seul centre ou d'une seule cohorte, susceptible de partager des caractéristiques techniques ou populationnelles spécifiques non représentatives d'un contexte d'application plus large.

### Sélection de variables et son piège méthodologique classique

De nombreux pipelines de machine learning biomédical incluent une étape de sélection de variables, visant à réduire le grand nombre de variables initiales à un sous-ensemble jugé le plus informatif pour la prédiction. Un piège méthodologique classique, mais malheureusement encore fréquent, consiste à réaliser cette sélection de variables sur l'ensemble complet des données, entraînement et test confondus, avant de séparer les données pour l'évaluation du modèle : cette pratique constitue une forme de fuite de données (*data leakage*), développée dans la partie 05 du corpus, car l'information de l'ensemble de test influence indirectement le choix des variables utilisées pour entraîner le modèle, produisant une estimation de performance artificiellement optimiste. La sélection de variables doit être réalisée exclusivement sur les données d'entraînement, à l'intérieur de chaque partition de validation croisée le cas échéant.

### Interprétabilité et biologie

Un modèle de machine learning performant en termes de prédiction n'est pas nécessairement interprétable en termes de mécanisme biologique sous-jacent, en particulier pour des modèles complexes tels que les réseaux de neurones profonds ou les méthodes d'ensemble. L'importance accordée par un modèle à une variable donnée (une caractéristique d'importance des variables, *feature importance*) doit être interprétée avec prudence comme un signal biologique potentiellement intéressant à explorer davantage, plutôt que comme une preuve directe d'un mécanisme causal, une distinction qui rejoint la discussion sur l'association et la causalité de la partie 05 du corpus.

### Rapportage et reproductibilité des modèles de machine learning

L'évaluation critique d'une étude de machine learning biomédical nécessite de vérifier la disponibilité du code, des données ou au moins d'une description suffisamment détaillée du modèle (architecture, hyperparamètres, procédure d'entraînement) pour envisager une reproduction ou une réplication indépendante, un point développé plus largement dans la partie 08 du corpus consacrée à la reproductibilité.

## Exemple biomédical

Une étude propose un modèle de machine learning intégrant des données génomiques, transcriptomiques et cliniques pour prédire la réponse à une immunothérapie en oncologie, rapportant une AUC de 0,95 obtenue par validation croisée à cinq plis sur une cohorte unique de soixante patients d'un seul centre. Un lecteur critique note que cette performance, bien qu'impressionnante, repose sur un nombre d'échantillons très limité par rapport à la complexité du modèle multi-omique employé, provient d'un seul centre susceptible d'introduire des caractéristiques techniques ou populationnelles spécifiques, et n'a fait l'objet d'aucune validation sur une cohorte externe indépendante, ce qui limite fortement la confiance à accorder à cette performance pour un usage clinique généralisé au-delà de ce contexte spécifique.

## Comment le reconnaître dans un article

Les Methods d'une étude de machine learning biomédical décrivent typiquement l'architecture ou le type de modèle employé, la méthode de sélection de variables et son positionnement par rapport à la séparation entraînement-test, la méthode de validation (croisée, ensemble de test unique, validation externe), et les métriques de performance rapportées.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'absence de description claire du moment où la sélection de variables a été réalisée par rapport à la séparation entraînement-test, l'absence de validation externe pour un modèle présenté comme cliniquement applicable, et une performance rapportée exceptionnellement élevée sur un échantillon de petite taille, souvent le signe d'un surajustement non détecté.

## Application pratique

Pour toute étude de machine learning biomédical lue, recherchez explicitement à quel moment la sélection de variables a été réalisée par rapport à la séparation des données, et si une validation externe, sur une cohorte indépendante, a été réalisée avant d'accepter la performance rapportée comme représentative d'un usage clinique réel.

## Erreurs fréquentes

Accepter une performance de modèle exceptionnellement élevée (AUC proche de 1) sur un petit échantillon comme une preuve de la qualité du modèle, sans envisager qu'une telle performance, dans ce contexte de petite taille d'échantillon et de grande dimension des données, est souvent le signe d'un surajustement ou d'une fuite de données non détectée.

## Méthode du chercheur expérimenté

Un chercheur expérimenté se méfie systématiquement d'une performance de modèle exceptionnellement élevée obtenue sur un petit échantillon, considérant qu'une performance plus modeste mais validée sur une cohorte externe indépendante est généralement plus digne de confiance qu'une performance apparemment excellente mais uniquement évaluée par validation croisée interne.

## Checklist

- [ ] La sélection de variables a-t-elle été réalisée exclusivement sur les données d'entraînement, sans fuite d'information de l'ensemble de test ?
- [ ] Une validation externe sur une cohorte indépendante a-t-elle été réalisée, en particulier pour un modèle présenté comme cliniquement applicable ?
- [ ] Le rapport entre nombre d'échantillons et complexité du modèle (nombre de variables, nombre de paramètres) est-il raisonnable ?
- [ ] L'architecture, les hyperparamètres et la procédure d'entraînement du modèle sont-ils décrits avec suffisamment de détail pour une reproduction ?

## Ce qu'il faut retenir

L'intégration multi-omique et le machine learning biomédical accentuent le défi de la grande dimension et le risque de surajustement déjà présents dans les études omiques classiques. Une performance de modèle élevée, en l'absence de validation externe sur une cohorte indépendante, doit être interprétée avec une prudence proportionnelle à la petitesse de l'échantillon et à la complexité du modèle employé.

## Questions d'auto-évaluation

1. Pourquoi la sélection de variables réalisée sur l'ensemble complet des données, avant séparation entraînement-test, constitue-t-elle une fuite de données ?
2. Pourquoi la validation croisée, bien qu'utile, ne remplace-t-elle pas une véritable validation externe ?
3. Pourquoi une performance de modèle exceptionnellement élevée sur un petit échantillon doit-elle éveiller la suspicion plutôt que la confiance ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
