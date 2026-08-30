# Erreurs statistiques fréquentes et comment les détecter

## Objectifs d'apprentissage

Reconnaître les erreurs statistiques les plus fréquentes rencontrées dans la littérature biomédicale : p-hacking, HARKing, surajustement, data leakage, gestion inadéquate des données manquantes, et savoir formuler la question méthodologique appropriée face à chacune.

## Pourquoi ce concept est important

Ces erreurs sont souvent plus subtiles que les biais méthodologiques classiques, car elles surviennent au stade de l'analyse des données plutôt qu'au stade de la conception de l'étude, et peuvent affecter même des études par ailleurs bien conçues. Elles sont documentées comme des contributeurs majeurs à la difficulté de réplication de nombreux résultats publiés en sciences biomédicales et comportementales.

## Comprendre intuitivement

Chacune de ces erreurs partage un mécanisme commun : l'exploitation, consciente ou non, de degrés de liberté analytiques (le choix parmi de multiples façons possibles d'analyser les mêmes données) pour obtenir un résultat significatif ou une performance favorable, sans que ce résultat ne reflète nécessairement un effet réel généralisable.

## Définition scientifique

Le p-hacking désigne la pratique consistant à essayer de multiples analyses, transformations de variables ou sous-groupes jusqu'à obtenir un résultat statistiquement significatif, sans rapporter les analyses non significatives essayées. Le HARKing (*hypothesizing after results are known*) désigne la pratique consistant à formuler une hypothèse après avoir observé les résultats, tout en la présentant comme si elle avait été formulée a priori.

## Explication approfondie

### P-hacking

Le p-hacking exploite ce que la littérature méthodologique appelle les degrés de liberté du chercheur (*researcher degrees of freedom*) : de multiples choix légitimes en apparence, tels que le choix des variables à inclure dans un modèle, le choix du seuil de définition d'un outcome, le choix d'exclure ou non certains sujets, le choix du test statistique, ou le moment d'arrêt de la collecte de données. Chacun de ces choix, exploré séparément jusqu'à obtenir un résultat significatif, augmente considérablement le risque de faux positif au-delà du seuil nominal de 5 % annoncé pour l'analyse finalement rapportée, même sans qu'aucune fraude délibérée ne soit nécessairement en cause. Ce phénomène est distinct du problème des comparaisons multiples développé dans la partie 04 du corpus, bien qu'apparenté : le p-hacking implique typiquement une sélection a posteriori de l'analyse rapportée parmi plusieurs essayées, plutôt qu'un ensemble de tests tous rapportés et corrigés collectivement.

### HARKing

Le HARKing consiste à observer un résultat inattendu dans les données, puis à rédiger l'introduction de l'article comme si cette relation avait été l'hypothèse testée depuis le départ. Cette pratique masque la nature exploratoire du résultat et le présente à tort comme une confirmation d'hypothèse, ce qui gonfle artificiellement sa crédibilité apparente aux yeux du lecteur, alors qu'un résultat obtenu par exploration a posteriori des données mérite un niveau de scepticisme bien supérieur à un résultat confirmant une hypothèse pré-spécifiée, en raison précisément du problème des comparaisons multiples implicites dans toute exploration de données.

### Analyse post hoc présentée comme analyse a priori

Une variante fréquente du HARKing consiste à présenter une analyse en sous-groupe ou un outcome secondaire, identifié après avoir observé les données, comme s'il s'agissait d'une analyse planifiée depuis la conception de l'étude. Le pré-enregistrement des protocoles d'étude, développé dans la partie 12 du corpus, constitue la principale protection méthodologique contre ce type de dérive, en fixant publiquement les hypothèses et analyses prévues avant l'observation des résultats.

### Surajustement (overfitting)

Le surajustement survient lorsqu'un modèle statistique ou prédictif s'ajuste non seulement au signal réel présent dans les données, mais également au bruit spécifique de l'échantillon d'entraînement, produisant une performance apparente excellente sur ces données mais une performance dégradée sur de nouvelles données. Ce risque est particulièrement élevé lorsque le nombre de variables ou de paramètres du modèle est grand par rapport au nombre d'observations disponibles, comme évoqué dans la partie 03 et la partie 04 du corpus à propos du rapport entre nombre de variables et nombre d'événements.

### Data leakage (fuite de données)

Le data leakage désigne une situation où des informations provenant de l'ensemble de test ou de validation, ou des informations qui ne seraient pas disponibles au moment réel de la prédiction, s'infiltrent dans le processus d'entraînement d'un modèle, produisant une estimation de performance artificiellement optimiste. Un exemple fréquent en bioinformatique est la normalisation des données réalisée sur l'ensemble complet du jeu de données, entraînement et test confondus, avant la séparation entre les deux ensembles : cette pratique permet à l'information statistique de l'ensemble de test d'influencer indirectement le prétraitement des données d'entraînement.

### Gestion incorrecte des valeurs manquantes

Les données manquantes (*missing data*) sont fréquentes en recherche biomédicale et leur traitement inapproprié constitue une source d'erreur fréquente. L'analyse restreinte aux seuls cas complets (*complete case analysis*), c'est-à-dire l'exclusion de tout sujet présentant une donnée manquante sur n'importe quelle variable du modèle, est simple mais peut introduire un biais si les données manquantes ne sont pas distribuées de façon aléatoire par rapport aux variables étudiées, en plus de réduire la puissance statistique de l'étude. Des méthodes d'imputation, remplaçant les valeurs manquantes par des estimations plausibles à partir des autres données disponibles, peuvent limiter ce biais lorsque le mécanisme des données manquantes le justifie, mais doivent être explicitement décrites et justifiées.

### Exclusion injustifiée de données

L'exclusion de sujets ou d'observations en cours d'analyse, sans critère pré-spécifié et objectivement justifié, constitue une forme spécifique de degré de liberté analytique exploitable pour obtenir un résultat plus favorable. Un lecteur critique vérifie systématiquement si les critères d'exclusion appliqués pendant l'analyse, distincts des critères d'exclusion initiaux de la population étudiée, sont explicitement justifiés et cohérents avec un plan d'analyse défini a priori.

## Exemple biomédical

Une étude teste l'association entre un biomarqueur et la réponse à un traitement, en explorant successivement plusieurs seuils de positivité du biomarqueur, plusieurs définitions de la réponse clinique, et plusieurs sous-groupes de patients, jusqu'à identifier une combinaison produisant une valeur p significative, qui est alors seule rapportée dans l'article comme le résultat principal, sans mention des analyses alternatives explorées. Un lecteur critique, en l'absence de toute mention d'un protocole d'analyse pré-spécifié, ne peut pas distinguer ce scénario de p-hacking d'une analyse rigoureusement planifiée a priori, ce qui justifie un niveau de scepticisme accru face à un résultat unique isolé, en particulier lorsque le seuil ou la définition utilisés semblent inhabituels par rapport à la littérature du domaine.

## Comment le reconnaître dans un article

Les signaux d'alerte incluent l'absence de mention d'un protocole ou d'un plan d'analyse statistique pré-spécifié, des seuils de définition de variables inhabituels et non justifiés par la littérature existante, de multiples sous-groupes explorés dont un seul est rapporté comme significatif, et une performance de modèle prédictif rapportée uniquement sur les données d'entraînement.

## Comment détecter les erreurs associées

Comparer systématiquement l'hypothèse formulée dans l'introduction à l'analyse effectivement mise en avant dans les résultats et l'abstract : une discordance entre les deux, ou une hypothèse formulée en termes étonnamment précis et alignés parfaitement sur le résultat obtenu, est un signal possible de HARKing.

## Application pratique

Recherchez systématiquement, pour toute étude comportant une composante d'analyse statistique complexe ou de modélisation prédictive, une mention de pré-enregistrement du protocole, de plan d'analyse statistique fixé a priori, ou de séparation stricte entre données d'entraînement et de validation.

## Erreurs fréquentes

Accepter sans réserve un résultat statistique unique et isolé, particulièrement saillant ou surprenant, sans se demander combien d'analyses alternatives ont pu être explorées avant d'aboutir à ce résultat spécifique.

## Méthode du chercheur expérimenté

Un chercheur expérimenté se méfie systématiquement d'un résultat statistique remarquablement net et parfaitement aligné sur l'hypothèse énoncée, en particulier en l'absence de tout protocole pré-enregistré, et recherche activement des indices de flexibilité analytique non rapportée.

## Checklist

- [ ] Un protocole ou un plan d'analyse statistique pré-spécifié est-il mentionné ?
- [ ] Les seuils et définitions de variables employés sont-ils cohérents avec la littérature existante, plutôt qu'optimisés a posteriori ?
- [ ] La performance d'un modèle prédictif est-elle rapportée sur un ensemble de validation distinct de l'ensemble d'entraînement ?
- [ ] Le traitement des données manquantes et l'exclusion éventuelle de sujets en cours d'analyse sont-ils explicitement justifiés ?

## Ce qu'il faut retenir

Le p-hacking, le HARKing, le surajustement, le data leakage et la gestion inadéquate des données manquantes partagent un mécanisme commun : l'exploitation de degrés de liberté analytiques pour obtenir un résultat favorable qui ne reflète pas nécessairement un effet réel généralisable. Le pré-enregistrement d'un plan d'analyse et la validation externe des modèles prédictifs sont les principales protections contre ces erreurs.

## Questions d'auto-évaluation

1. En quoi le p-hacking diffère-t-il du simple problème des comparaisons multiples développé dans la partie 04 du corpus ?
2. Pourquoi le HARKing gonfle-t-il artificiellement la crédibilité apparente d'un résultat exploratoire ?
3. Comment le data leakage peut-il produire une estimation de performance artificiellement optimiste pour un modèle prédictif ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`, notamment les travaux fondateurs sur les degrés de liberté du chercheur et le manifeste pour une science reproductible.
