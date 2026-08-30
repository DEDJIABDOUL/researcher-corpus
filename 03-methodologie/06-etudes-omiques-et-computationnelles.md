# Les études omiques et computationnelles

## Objectifs d'apprentissage

Comprendre les spécificités méthodologiques des études omiques et computationnelles par rapport aux études cliniques ou épidémiologiques classiques, et savoir identifier les éléments propres à ces designs qui appellent une lecture critique adaptée.

## Pourquoi ce concept est important

Les études génomiques, transcriptomiques et plus largement omiques, ainsi que les études reposant sur des méthodes computationnelles et de machine learning, se sont multipliées dans la littérature biomédicale et posent des questions méthodologiques distinctes des études cliniques classiques : le nombre de variables mesurées y dépasse très largement le nombre de sujets étudiés, ce qui change fondamentalement l'approche statistique et les risques d'erreur.

## Comprendre intuitivement

Une étude clinique classique compare typiquement un petit nombre de variables prédéfinies entre des groupes de sujets. Une étude omique mesure typiquement des dizaines de milliers de variables (gènes, protéines, métabolites, positions génomiques) sur un nombre de sujets souvent bien plus restreint. Cette inversion du rapport entre nombre de variables et nombre de sujets, appelée situation de grande dimension (*high-dimensional data*, situation où le nombre de variables p dépasse largement le nombre d'observations n), change la nature des problèmes statistiques rencontrés : le risque de faux positifs par hasard sur un grand nombre de tests devient central, et le risque de surajustement dans les modèles prédictifs devient majeur.

## Définition scientifique

Une étude omique est une étude mesurant de façon systématique et à grande échelle un type de molécules biologiques donné : le génome (génomique), le transcriptome (transcriptomique), l'épigénome (épigénomique), le protéome (protéomique), le métabolome (métabolomique), ou une combinaison de plusieurs de ces niveaux (multi-omique). Une étude computationnelle biomédicale désigne plus largement une étude reposant sur l'analyse de données complexes à l'aide d'outils bioinformatiques, statistiques avancés ou de méthodes d'apprentissage automatique.

## Explication approfondie

### La situation de grande dimension et ses conséquences

Lorsque le nombre de variables mesurées dépasse très largement le nombre de sujets, deux conséquences directes doivent guider la lecture critique. D'abord, tester une association entre chaque variable et l'outcome, un gène après l'autre par exemple, expose à un nombre considérable de tests statistiques, ce qui, sans correction adaptée, produit de nombreux faux positifs par le seul effet du hasard : ce problème des comparaisons multiples est développé en détail dans la partie 04 du corpus. Ensuite, tout modèle prédictif construit à partir d'un grand nombre de variables sur un échantillon restreint risque de s'ajuster aux particularités de cet échantillon plutôt qu'à un signal biologique généralisable, un phénomène appelé surajustement (*overfitting*), développé dans la partie 05 du corpus.

### Le pipeline analytique comme objet de lecture critique

Contrairement à une étude clinique, où la méthode statistique se résume souvent à un test ou un modèle unique, une étude omique repose sur un enchaînement de nombreuses étapes computationnelles : contrôle qualité des données brutes, filtrage, normalisation, correction d'effets de lot (*batch effects*), analyse statistique proprement dite, puis souvent une étape d'interprétation biologique (analyse d'enrichissement fonctionnel, par exemple). Chacune de ces étapes comporte des choix de paramètres qui peuvent influencer substantiellement le résultat final. La partie 07 du corpus détaille ce pipeline pour chaque type de données omiques.

### Validation interne et validation externe des modèles prédictifs

Une étude computationnelle proposant un modèle prédictif, par exemple une signature génomique pronostique, doit distinguer clairement la performance du modèle sur les données ayant servi à son entraînement (*training set*), sur des données mises de côté au sein de la même étude pour l'évaluer (*validation set* ou *test set*), et sur un ensemble de données totalement indépendant, idéalement issu d'un autre centre ou d'une autre cohorte (*external validation*). Une performance élevée uniquement rapportée sur les données d'entraînement, sans validation externe, n'apporte qu'une preuve très limitée de la généralisabilité du modèle.

### La reproductibilité computationnelle comme exigence spécifique

Au-delà de la reproductibilité méthodologique générale abordée dans la partie 08 du corpus, les études omiques et computationnelles posent une exigence supplémentaire : la reproductibilité computationnelle, c'est-à-dire la capacité, à partir du code, des données et des paramètres rapportés, à obtenir exactement le même résultat numérique. Cette exigence dépend de la disponibilité du code, des versions logicielles utilisées, et parfois d'une valeur d'initialisation aléatoire (*random seed*) pour les méthodes stochastiques.

## Exemple biomédical

Une étude transcriptomique compare l'expression de vingt mille gènes entre trente échantillons tumoraux et vingt échantillons de tissu sain, dans le but d'identifier une signature génique associée au pronostic. Un lecteur critique vérifie d'abord si une correction pour comparaisons multiples a été appliquée sur les vingt mille tests effectués. Il vérifie ensuite si une signature prédictive proposée à partir de ces données a été validée sur un ensemble indépendant de patients, distinct de celui ayant servi à l'identifier, ou si elle repose uniquement sur une performance mesurée sur les mêmes cinquante échantillons ayant servi à la construire, ce qui constituerait une évaluation optimiste et potentiellement trompeuse de sa valeur prédictive réelle.

## Comment le reconnaître dans un article

Repérer la mention du nombre de variables mesurées (nombre de gènes, de sondes, de positions génomiques) en comparaison du nombre de sujets inclus, la présence ou l'absence d'une méthode de correction pour comparaisons multiples, et la présence ou l'absence d'une cohorte de validation indépendante pour tout modèle prédictif proposé.

## Comment détecter les erreurs associées

Les signaux d'alerte principaux sont l'absence de correction pour comparaisons multiples malgré un grand nombre de tests réalisés, l'absence de validation externe pour un modèle prédictif présenté comme cliniquement utilisable, et l'absence de description suffisamment détaillée du pipeline analytique pour envisager une reproduction, notamment l'absence de mention des versions logicielles ou des paramètres utilisés.

## Application pratique

Pour toute étude omique ou computationnelle lue, identifiez explicitement le rapport entre nombre de variables et nombre de sujets, la méthode de correction pour comparaisons multiples employée, et la présence ou l'absence d'une validation externe pour tout résultat prédictif.

## Erreurs fréquentes

Accepter la performance d'un modèle prédictif rapportée uniquement sur les données d'entraînement comme preuve de sa valeur clinique, sans rechercher si une validation sur un ensemble indépendant a été réalisée.

## Méthode du chercheur expérimenté

Un chercheur expérimenté commence systématiquement, pour une étude omique, par calculer mentalement le rapport entre nombre de variables et nombre de sujets, car ce rapport détermine à lui seul le niveau de vigilance à adopter concernant le risque de faux positifs et de surajustement dans le reste de l'analyse.

## Checklist

- [ ] Le rapport entre nombre de variables et nombre de sujets a-t-il été identifié ?
- [ ] Une méthode de correction pour comparaisons multiples a-t-elle été appliquée et rapportée ?
- [ ] Un modèle prédictif proposé a-t-il été validé sur un ensemble indépendant, distinct de l'ensemble d'entraînement ?
- [ ] Le pipeline analytique est-il décrit avec suffisamment de détail pour envisager une reproduction (versions logicielles, paramètres) ?

## Ce qu'il faut retenir

Les études omiques et computationnelles inversent le rapport habituel entre nombre de variables et nombre de sujets, ce qui déplace le risque méthodologique principal vers les faux positifs liés aux tests multiples et le surajustement des modèles prédictifs. La validation externe est le critère le plus discriminant de la fiabilité d'un résultat prédictif issu de ce type d'étude.

## Questions d'auto-évaluation

1. Pourquoi la situation de grande dimension change-t-elle fondamentalement l'approche statistique par rapport à une étude clinique classique ?
2. Quelle différence sépare la validation interne et la validation externe d'un modèle prédictif ?
3. Pourquoi la reproductibilité computationnelle constitue-t-elle une exigence supplémentaire par rapport à la reproductibilité méthodologique générale ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md` et la partie 07 du corpus pour un développement complet des pipelines analytiques par type de données omiques.
