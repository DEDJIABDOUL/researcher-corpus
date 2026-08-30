# Pipelines, contrôle qualité et environnement computationnel

## Objectifs d'apprentissage

Comprendre pourquoi la reproductibilité computationnelle constitue une exigence distincte de la reproductibilité méthodologique générale, et connaître les éléments concrets à rechercher dans un article pour évaluer si son pipeline analytique est reproductible.

## Pourquoi ce concept est important

Ce chapitre synthétise, de façon transversale à l'ensemble de la partie 07, l'exigence de reproductibilité computationnelle déjà évoquée à plusieurs reprises pour les études omiques. Il prépare directement la partie 08 du corpus, consacrée plus largement à la reproductibilité, en détaillant les éléments spécifiques au contexte bioinformatique.

## Comprendre intuitivement

Un résultat scientifique obtenu par une analyse computationnelle complexe, impliquant de multiples logiciels, versions et paramètres, ne peut être considéré comme fiable que si un autre chercheur, disposant des mêmes données et des mêmes informations méthodologiques, peut en principe obtenir le même résultat. Cette exigence, évidente en théorie, est en pratique fréquemment compromise par un rapportage insuffisant des détails techniques du pipeline analytique employé.

## Définition scientifique

La reproductibilité computationnelle (*computational reproducibility*) désigne la capacité à obtenir exactement le même résultat numérique à partir des mêmes données brutes, en suivant les mêmes étapes analytiques décrites dans une publication, incluant les mêmes logiciels, versions et paramètres.

## Explication approfondie

### Les éléments nécessaires à la reproductibilité computationnelle

Cinq éléments sont généralement nécessaires pour qu'un pipeline bioinformatique soit réellement reproductible : la disponibilité des données brutes ou suffisamment prétraitées pour permettre de reprendre l'analyse à un point de départ clair, la disponibilité du code source utilisé pour chaque étape de l'analyse, la mention précise des versions de chaque logiciel et de chaque librairie utilisée, la mention de l'ensemble des paramètres utilisés à chaque étape (et non uniquement les paramètres par défaut supposés implicites), et, pour les méthodes comportant une composante stochastique (certains algorithmes de machine learning, certaines méthodes de rééchantillonnage), la valeur d'initialisation aléatoire (*random seed*) utilisée.

### Pourquoi la version des logiciels importe

Les logiciels bioinformatiques évoluent fréquemment, et une nouvelle version peut modifier substantiellement les résultats produits par rapport à une version antérieure, en raison de changements d'algorithmes, de corrections de bugs, ou de modifications des paramètres par défaut. Une publication ne précisant pas la version exacte des logiciels employés rend, en toute rigueur, impossible une reproduction fidèle de l'analyse, même si le code et les données sont par ailleurs disponibles.

### Environnements de calcul reproductibles

Pour garantir une reproductibilité complète au-delà des seules versions logicielles individuelles, certaines études documentent l'ensemble de leur environnement computationnel à l'aide d'outils de conteneurisation ou de gestion d'environnement (permettant de figer l'ensemble des dépendances logicielles dans un état reproductible), une pratique de plus en plus recommandée mais encore inégalement adoptée dans la littérature bioinformatique publiée.

### Disponibilité du code et des données comme signal de qualité

Au-delà de son utilité directe pour une éventuelle tentative de reproduction, la disponibilité du code source et des données, par exemple via un dépôt public associé à la publication, constitue en elle-même un signal indirect de rigueur méthodologique : elle témoigne d'une volonté de transparence de la part des auteurs et, en pratique, incite à une plus grande rigueur dans la documentation du pipeline analytique, sachant que celui-ci pourra être examiné par d'autres chercheurs.

### Documentation du pipeline dans les Methods contre le matériel supplémentaire

Il est fréquent que les détails complets d'un pipeline bioinformatique ne soient pas intégralement rapportés dans le corps principal des Methods, en raison de contraintes d'espace imposées par de nombreuses revues, mais renvoyés au matériel supplémentaire ou à un dépôt de code externe. Un lecteur critique cherchant à évaluer la rigueur complète d'un pipeline bioinformatique doit donc systématiquement consulter ce matériel supplémentaire, plutôt que de se limiter au résumé souvent condensé présenté dans le corps de l'article.

## Exemple biomédical

Un article de génomique du cancer rapporte l'identification de variants génétiques associés à la résistance à un traitement, en mentionnant uniquement « variant calling was performed using standard bioinformatics pipelines », sans préciser les logiciels, versions, ni paramètres employés, ni fournir de lien vers un dépôt de code. Un lecteur critique reconnaît immédiatement que cette description est insuffisante pour toute tentative de reproduction : le choix des logiciels de détection de variants et leurs paramètres, notamment les seuils de qualité appliqués pour filtrer les variants candidats, peuvent substantiellement influencer la liste finale de variants rapportés, rendant les résultats de cette étude difficiles à évaluer de façon critique complète en l'absence de ces informations.

## Comment le reconnaître dans un article

Rechercher, dans les Methods et le matériel supplémentaire, une section dédiée à la disponibilité des données et du code (*data and code availability*), de plus en plus fréquemment exigée par les revues scientifiques, ainsi que les mentions explicites de versions logicielles, généralement présentées entre parenthèses après le nom de chaque outil cité.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'emploi d'expressions vagues telles que « standard pipeline » ou « in-house scripts » sans détail supplémentaire ni référence à un dépôt de code, l'absence de mention de versions logicielles, et l'absence de toute section consacrée à la disponibilité des données et du code.

## Application pratique

Pour toute étude bioinformatique lue, recherchez explicitement la présence des cinq éléments de reproductibilité computationnelle listés dans ce chapitre, et évaluez le niveau de confiance à accorder aux résultats en fonction du nombre d'éléments effectivement disponibles.

## Erreurs fréquentes

Accepter une description vague du pipeline analytique (« standard pipeline », « in-house scripts ») comme suffisante, sans rechercher activement les détails de versions et de paramètres, souvent disponibles uniquement dans le matériel supplémentaire ou un dépôt de code externe.

## Méthode du chercheur expérimenté

Un chercheur expérimenté consulte systématiquement le matériel supplémentaire et recherche un lien vers un dépôt de code avant de juger de la rigueur complète d'un pipeline bioinformatique, sachant que le corps principal de l'article, souvent contraint en longueur, ne présente généralement qu'un résumé condensé et parfois insuffisant du pipeline réellement employé.

## Checklist

- [ ] Les versions précises de chaque logiciel et librairie employés sont-elles rapportées ?
- [ ] Les paramètres utilisés à chaque étape du pipeline sont-ils explicitement mentionnés, au-delà des seuls paramètres par défaut ?
- [ ] Le code source est-il disponible, via un dépôt public ou sur demande ?
- [ ] Les données brutes ou suffisamment prétraitées sont-elles disponibles pour permettre une reprise de l'analyse ?
- [ ] Une valeur d'initialisation aléatoire est-elle rapportée pour les méthodes comportant une composante stochastique ?

## Ce qu'il faut retenir

La reproductibilité computationnelle exige la disponibilité conjointe des données, du code, des versions logicielles précises et des paramètres employés à chaque étape du pipeline. Une description vague du pipeline analytique, fréquente dans le corps principal des articles en raison des contraintes d'espace, doit inciter à consulter systématiquement le matériel supplémentaire.

## Questions d'auto-évaluation

1. Pourquoi la seule disponibilité du code source, sans mention des versions logicielles employées, ne garantit-elle pas une reproductibilité computationnelle complète ?
2. Pourquoi la disponibilité du code et des données constitue-t-elle un signal indirect de rigueur méthodologique, au-delà de son utilité directe pour une reproduction ?
3. Pourquoi est-il souvent nécessaire de consulter le matériel supplémentaire plutôt que le seul corps principal de l'article pour évaluer la rigueur d'un pipeline bioinformatique ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md` et la partie 08 du corpus pour un développement complet de la reproductibilité au sens large.
