# Pièges de traduction fréquents

## Objectifs d'apprentissage

Identifier les faux-amis et les erreurs de traduction les plus fréquentes lorsqu'un lecteur francophone lit un article scientifique biomédical en anglais, en particulier autour du vocabulaire statistique.

## Pourquoi ce concept est important

Certains mots anglais très courants dans les articles scientifiques ont un sens technique précis qui diffère de leur sens courant ou de leur apparence de faux-ami avec le français. Une mauvaise traduction de ces termes conduit directement à une mauvaise interprétation statistique, indépendamment de la compréhension globale de l'article.

## Comprendre intuitivement

Un mot comme *significant* possède en anglais scientifique un sens technique strict, lié à un seuil statistique, très différent de son sens courant d'« important » ou de « notable ». Confondre les deux sens conduit à surestimer systématiquement l'importance réelle d'un résultat.

## Définition scientifique

Un faux-ami statistique est un terme dont la traduction littérale ou la ressemblance orthographique avec un mot français induit une interprétation erronée de sa signification technique en contexte scientifique.

## Explication approfondie

### significant

En anglais courant, *significant* signifie important ou notable. En anglais statistique, *statistically significant* signifie uniquement qu'un test statistique a produit une valeur p inférieure à un seuil prédéfini, conventionnellement 0,05. Un résultat statistiquement significatif peut correspondre à une différence cliniquement négligeable, en particulier dans un grand échantillon. Inversement, un résultat cliniquement important peut ne pas atteindre la significativité statistique dans un petit échantillon, en raison d'un manque de puissance. Ce piège est développé en détail dans la partie 04 du corpus, au chapitre sur la puissance statistique et la taille d'effet.

### control

En anglais, *control* désigne à la fois le groupe témoin d'une étude (*control group*) et l'action d'ajuster statistiquement pour une variable (*controlling for*, *after controlling for*). Ces deux usages n'ont rien à voir l'un avec l'autre et doivent être distingués selon le contexte : un groupe de comparaison expérimental d'une part, un ajustement statistique dans un modèle multivarié d'autre part.

### association / correlation

En français, « association » et « corrélation » sont parfois employés de façon interchangeable dans le langage courant. En anglais scientifique, *correlation* désigne spécifiquement une relation linéaire entre deux variables continues, généralement quantifiée par un coefficient de corrélation, tandis qu'*association* est un terme plus général désignant tout lien statistique observé, quelle que soit sa forme ou le type de variables concernées. Un article peut donc rapporter une *association* sans qu'il s'agisse techniquement d'une *correlation*.

### significant interaction

*Interaction* en statistique ne signifie pas une relation générale entre deux facteurs, mais un phénomène précis : l'effet d'une variable sur l'outcome diffère selon le niveau d'une autre variable. Une *significant interaction* signifie que cette différence d'effet est statistiquement détectée, ce qui a des implications directes sur la façon d'interpréter les effets principaux du modèle, développées dans la partie 05 du corpus.

### power

*Power* en français se traduit par « puissance », mais le terme technique *statistical power* désigne précisément la probabilité de détecter un effet réel s'il existe, et non une notion vague de force ou d'ampleur d'un résultat. Une étude peut être « sous-puissante » (*underpowered*), c'est-à-dire avoir une probabilité insuffisante de détecter un effet réel.

### prevalence / incidence

Ces deux termes épidémiologiques sont fréquemment confondus. *Prevalence* désigne la proportion de personnes atteintes d'une condition à un instant donné, dans une population donnée. *Incidence* désigne le nombre de nouveaux cas apparaissant pendant une période donnée. La confusion entre les deux conduit à des erreurs d'interprétation fréquentes dans les études épidémiologiques.

### specificity / sensitivity

*Sensitivity* (sensibilité) désigne la capacité d'un test à détecter correctement les cas réellement positifs. *Specificity* (spécificité) désigne sa capacité à identifier correctement les cas réellement négatifs. Ces deux termes sont souvent confondus par un lecteur non familier des tests diagnostiques, alors qu'ils répondent à des questions cliniques opposées, développées dans la partie 04 du corpus.

### confounding

*Confounding* se traduit par « facteur de confusion » et non par « confusion » au sens courant du terme, qui évoquerait un simple manque de clarté. Un facteur de confusion est une variable qui influence à la fois l'exposition étudiée et l'outcome, créant une association apparente qui peut ne pas refléter un effet causal réel de l'exposition. Ce concept central est développé dans la partie 05 du corpus.

### robust

*Robust* en anglais statistique désigne une méthode ou un résultat peu sensible à des violations d'hypothèses ou à des valeurs aberrantes (*robust to outliers*, *robust standard errors*), et non simplement un résultat solide au sens général du terme.

### trend / trend toward significance

L'expression *a trend toward significance* ou *approached significance* est employée par certains auteurs pour décrire un résultat dont la valeur p est proche du seuil sans l'atteindre, par exemple p=0,07. Cette formulation est statistiquement contestable : un résultat non significatif reste non significatif, et présenter une « tendance vers la significativité » peut constituer une forme de surinterprétation, développée dans la partie 05 du corpus au chapitre sur les erreurs statistiques fréquentes.

## Exemple biomédical

Un article rapporte : « Patients receiving the new treatment showed a significant improvement in tumor response rate (p=0.049), although the effect size was small ». Un lecteur qui traduit *significant* par « important » conclura à un bénéfice clinique majeur. Un lecteur qui comprend le sens technique du terme sait que ce résultat signifie seulement qu'un test statistique a franchi de justesse le seuil conventionnel, et que la phrase elle-même signale, via la mention explicite de la petite taille d'effet, que la pertinence clinique reste limitée.

## Comment le reconnaître dans un article

Chaque fois que l'un de ces termes apparaît, vérifier mentalement s'il est employé dans son sens technique précis plutôt que dans son sens courant, et rechercher la valeur chiffrée qui l'accompagne (valeur p, taille d'effet, intervalle de confiance) plutôt que de se fier au mot seul.

## Comment détecter les erreurs associées

Une association fréquente entre l'emploi du mot *significant* sans accompagnement d'une taille d'effet est un signal d'alerte : cela peut indiquer que les auteurs mettent en avant la significativité statistique sans discuter la pertinence pratique du résultat.

## Application pratique

Constituez une liste personnelle des faux-amis rencontrés dans votre domaine spécifique de lecture, notamment en génomique et en oncologie, où le vocabulaire technique anglais est particulièrement dense.

## Erreurs fréquentes

Traduire *significant* par « important » de façon systématique, ce qui est probablement l'erreur de traduction la plus fréquente et la plus lourde de conséquences en lecture critique de la littérature biomédicale.

## Méthode du chercheur expérimenté

Un chercheur expérimenté ne lit jamais le mot *significant* isolément : il cherche systématiquement la valeur p ou l'intervalle de confiance associé, ainsi que la taille d'effet, avant de se former une opinion sur l'importance réelle du résultat.

## Checklist

- [ ] Ai-je vérifié le sens technique de *significant* plutôt que son sens courant ?
- [ ] Ai-je distingué *control group* et *controlling for* selon le contexte ?
- [ ] Ai-je distingué *association* et *correlation* selon la nature des variables concernées ?
- [ ] Ai-je vérifié la signification exacte d'un terme épidémiologique comme *prevalence* ou *incidence* avant de l'interpréter ?

## Ce qu'il faut retenir

Le vocabulaire statistique anglais contient plusieurs termes dont le sens technique diverge fortement du sens courant ou de leur apparence en français. La maîtrise de ce vocabulaire technique est un prérequis à toute lecture critique rigoureuse.

## Questions d'auto-évaluation

1. Pourquoi un résultat *statistically significant* peut-il être cliniquement négligeable ?
2. Quelle est la différence exacte entre *sensitivity* et *specificity* ?
3. Pourquoi l'expression *a trend toward significance* est-elle statistiquement contestable ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md` ainsi que la partie 04 du corpus pour l'approfondissement statistique de chacun de ces termes.
