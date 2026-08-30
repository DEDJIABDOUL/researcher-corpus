# Comparaisons multiples et contrôle du taux de fausses découvertes

## Objectifs d'apprentissage

Comprendre pourquoi la réalisation d'un grand nombre de tests statistiques augmente mécaniquement le risque de faux positifs, et connaître les principales méthodes de correction, en particulier la correction de Bonferroni et le contrôle du taux de fausses découvertes.

## Pourquoi ce concept est important

Le problème des comparaisons multiples est particulièrement critique dans les études omiques, développées dans la partie 03 et la partie 07 du corpus, où des milliers de tests statistiques sont souvent réalisés simultanément. Il concerne cependant aussi des études plus classiques dès lors que de multiples outcomes, sous-groupes ou analyses exploratoires sont testés sans correction appropriée.

## Comprendre intuitivement

Si l'on réalise un grand nombre de tests statistiques indépendants, chacun avec un seuil de significativité de 5 %, on s'attend, par le seul effet du hasard, à observer environ 5 % de résultats faussement significatifs, même en l'absence de tout effet réel. Plus le nombre de tests réalisés est grand, plus le nombre absolu de faux positifs attendus par hasard augmente, même si le taux d'erreur par test individuel reste fixé à 5 %.

## Définition scientifique

Le taux d'erreur par famille de tests (*family-wise error rate*, FWER) est la probabilité de commettre au moins une erreur de type I parmi l'ensemble des tests réalisés dans une même analyse. Le taux de fausses découvertes (*false discovery rate*, FDR) est la proportion attendue de faux positifs parmi l'ensemble des résultats déclarés significatifs.

## Explication approfondie

### L'inflation du risque avec le nombre de tests

Si l'on réalise m tests statistiques indépendants, chacun au seuil de 5 %, sous l'hypothèse où aucun effet réel n'existe pour aucun d'entre eux, la probabilité d'observer au moins un résultat faussement significatif parmi les m tests est approximativement :

$$FWER \approx 1 - (1 - 0{,}05)^m$$

Pour m=20 tests indépendants, cette probabilité dépasse déjà 64 %. Pour m=20 000 tests, comme dans une étude d'expression génique testant chaque gène séparément, le nombre absolu de faux positifs attendus par hasard seul, sans aucune correction, atteindrait environ mille, un chiffre qui illustre directement pourquoi une correction est indispensable dans ce contexte.

### La correction de Bonferroni

La correction de Bonferroni ajuste le seuil de significativité en le divisant par le nombre de tests réalisés :

$$\alpha_{corrigé} = \frac{\alpha}{m}$$

Cette méthode contrôle strictement le taux d'erreur par famille de tests (FWER), garantissant une probabilité contrôlée de commettre ne serait-ce qu'une seule erreur de type I parmi l'ensemble des tests. Elle est simple à appliquer mais très conservatrice lorsque le nombre de tests est très élevé, ce qui augmente fortement le risque de faux négatifs, c'est-à-dire de manquer des effets réels, en particulier dans les contextes omiques comportant des dizaines de milliers de tests.

### Le contrôle du taux de fausses découvertes (procédure de Benjamini-Hochberg)

Le contrôle du taux de fausses découvertes, popularisé par la procédure de Benjamini-Hochberg, adopte une logique différente : plutôt que de contrôler la probabilité de commettre ne serait-ce qu'une seule erreur parmi tous les tests, il contrôle la proportion attendue de faux positifs parmi les résultats déclarés significatifs. Cette approche, moins conservatrice que la correction de Bonferroni, est particulièrement adaptée aux contextes omiques comportant un très grand nombre de tests, où l'objectif est souvent d'identifier un ensemble de candidats prometteurs pour une validation ultérieure, plutôt que d'éviter absolument tout faux positif au prix d'un grand nombre de faux négatifs.

### Valeur p ajustée et q-value

Dans les publications appliquant un contrôle du taux de fausses découvertes, les résultats sont souvent rapportés sous forme de valeurs p ajustées, parfois appelées q-values, directement comparables à un seuil conventionnel (par exemple, considérer comme significatif tout résultat avec une q-value inférieure à 0,05, ce qui signifie qu'environ 5 % des résultats déclarés significatifs sont attendus être des faux positifs).

### Analyses pré-spécifiées contre analyses exploratoires

Le problème des comparaisons multiples ne se limite pas aux contextes omiques à haute dimension : il s'applique également lorsqu'une étude clinique classique teste de multiples outcomes secondaires, de multiples sous-groupes, ou de multiples points temporels sans correction appropriée. La distinction entre analyse principale pré-spécifiée, protégée par le calcul de puissance et généralement non soumise à correction, et analyses secondaires ou exploratoires multiples, qui devraient en toute rigueur faire l'objet d'une correction ou, à défaut, être présentées explicitement comme exploratoires et non confirmatoires, est un point de vigilance central en lecture critique.

## Exemple biomédical

Une étude de génomique teste l'association entre vingt-cinq mille positions génétiques et le risque d'une maladie, sans appliquer de correction pour comparaisons multiples, et rapporte cinquante associations avec une valeur p inférieure à 0,05 comme des découvertes significatives. Compte tenu du nombre de tests réalisés, on attendrait environ mille deux cent cinquante résultats faussement significatifs par le seul effet du hasard si aucune association réelle n'existait, un nombre largement supérieur aux cinquante associations rapportées : ce résultat, en l'absence de toute correction, ne permet donc de tirer aucune conclusion fiable sur la réalité de ces associations.

## Comment le reconnaître dans un article

La méthode de correction pour comparaisons multiples, lorsqu'elle est appliquée, est mentionnée dans la sous-section statistique des Methods, souvent sous la forme « P values were adjusted for multiple testing using the Benjamini-Hochberg procedure » ou « a Bonferroni-corrected threshold was applied ».

## Comment détecter les erreurs associées

Le signal d'alerte le plus direct est l'absence totale de mention d'une correction pour comparaisons multiples dans une étude ayant manifestement réalisé un grand nombre de tests, en particulier dans un contexte omique ou dans une étude comportant de nombreuses analyses en sous-groupes ou de multiples outcomes secondaires.

## Application pratique

Pour toute étude rapportant de multiples résultats statistiques, estimez approximativement le nombre total de tests réalisés et vérifiez si une méthode de correction a été appliquée et rapportée. En son absence, traitez les résultats significatifs rapportés avec une prudence proportionnelle au nombre de tests effectués.

## Erreurs fréquentes

Accepter comme fiable un ensemble de résultats significatifs issus d'un grand nombre de tests sans vérifier qu'une correction pour comparaisons multiples a été appliquée, une omission particulièrement fréquente et particulièrement problématique dans les études omiques.

## Méthode du chercheur expérimenté

Un chercheur expérimenté calcule mentalement, pour toute étude comportant de multiples tests, le nombre de faux positifs attendus par hasard seul en l'absence de correction, et compare ce nombre au nombre de résultats significatifs effectivement rapportés, afin de juger si ces résultats dépassent réellement ce que le hasard produirait spontanément.

## Checklist

- [ ] Le nombre total de tests statistiques réalisés est-il identifiable, explicitement ou par estimation ?
- [ ] Une méthode de correction pour comparaisons multiples a-t-elle été appliquée et rapportée ?
- [ ] La méthode choisie (Bonferroni, contrôle du FDR) est-elle adaptée au contexte (nombre de tests, objectif confirmatoire ou exploratoire) ?
- [ ] Les analyses en sous-groupes ou secondaires multiples sont-elles présentées comme exploratoires plutôt que confirmatoires ?

## Ce qu'il faut retenir

Réaliser un grand nombre de tests statistiques sans correction augmente mécaniquement le nombre absolu de faux positifs attendus par hasard seul. La correction de Bonferroni contrôle strictement ce risque au prix d'une perte de puissance importante, tandis que le contrôle du taux de fausses découvertes offre un compromis mieux adapté aux contextes à très grand nombre de tests, notamment omiques.

## Questions d'auto-évaluation

1. Pourquoi le nombre absolu de faux positifs attendus par hasard augmente-t-il avec le nombre de tests réalisés, même à seuil de significativité individuel constant ?
2. Quelle différence conceptuelle sépare le contrôle du taux d'erreur par famille (FWER) et le contrôle du taux de fausses découvertes (FDR) ?
3. Pourquoi la correction de Bonferroni est-elle généralement jugée trop conservatrice dans les contextes omiques à très grand nombre de tests ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`. La procédure de Benjamini-Hochberg pour le contrôle du taux de fausses découvertes est une référence méthodologique centrale de ce chapitre.
