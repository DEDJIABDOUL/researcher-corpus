# Statistiques descriptives et distributions

## Objectifs d'apprentissage

Savoir choisir et interpréter correctement les mesures de tendance centrale et de dispersion selon la distribution des données, et savoir repérer si les auteurs d'un article ont fait un choix approprié pour décrire leurs données.

## Pourquoi ce concept est important

Les statistiques descriptives sont les premières informations chiffrées rencontrées dans un article, généralement dans le tableau 1. Leur bon choix, adapté à la distribution réelle des données, conditionne non seulement la clarté de la description mais aussi le choix ultérieur des tests statistiques inférentiels, développés dans les chapitres suivants de cette partie.

## Comprendre intuitivement

Résumer un ensemble de mesures suppose de choisir une valeur centrale représentative et une mesure de la dispersion des observations autour de cette valeur. Ce choix n'est pas neutre : la moyenne et l'écart-type sont adaptés à des données distribuées symétriquement, tandis que la médiane et l'intervalle interquartile sont plus robustes en présence d'asymétrie ou de valeurs extrêmes.

## Définition scientifique

La moyenne (*mean*) est la somme des valeurs divisée par leur nombre. La médiane (*median*) est la valeur séparant l'échantillon ordonné en deux moitiés égales. La variance mesure la dispersion des valeurs autour de la moyenne au carré, et l'écart-type (*standard deviation*, SD), sa racine carrée, ramène cette dispersion à l'unité de mesure d'origine. L'intervalle interquartile (*interquartile range*, IQR) est l'écart entre le 75e et le 25e percentile, contenant la moitié centrale des observations.

## Explication approfondie

### Notation et formules

Pour un échantillon de n observations x₁, x₂, ..., xₙ, la moyenne est notée x̄ et calculée par :

$$\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$$

L'écart-type de l'échantillon est calculé par :

$$s = \sqrt{\frac{1}{n-1}\sum_{i=1}^{n} (x_i - \bar{x})^2}$$

Le dénominateur n-1, plutôt que n, corrige un biais d'estimation lorsque la variance de la population est estimée à partir d'un échantillon plutôt que connue exactement ; cette correction est connue sous le nom de correction de Bessel.

### Pourquoi le choix entre moyenne et médiane n'est pas arbitraire

Lorsque la distribution des données est approximativement symétrique, la moyenne et la médiane sont proches, et la moyenne, accompagnée de l'écart-type, résume efficacement l'ensemble des données en exploitant toute l'information disponible. Lorsque la distribution est asymétrique (*skewed*), par exemple pour des variables biologiques comme la durée de séjour hospitalier, la concentration d'un biomarqueur, ou l'expression d'un gène, la moyenne est fortement influencée par les valeurs extrêmes et peut ne représenter aucune observation typique de l'échantillon. Dans ce cas, la médiane et l'intervalle interquartile offrent une description plus fidèle et plus robuste de la distribution réelle.

### Reconnaître une distribution asymétrique dans un tableau

Un signal simple, repérable sans accès aux données brutes, est la comparaison entre l'écart-type rapporté et la moyenne : un écart-type supérieur à la moyenne pour une variable qui ne peut pas être négative (une concentration, une durée, un âge) suggère fortement une distribution asymétrique, incompatible avec l'usage d'une moyenne et d'un écart-type comme résumé approprié. De même, la présence d'une valeur minimale proche de zéro et d'une valeur maximale très éloignée de la moyenne, lorsque l'étendue complète est rapportée, est un indice d'asymétrie.

### Outliers

Les valeurs aberrantes (*outliers*) sont des observations s'écartant fortement du reste de l'échantillon. Leur présence peut refléter une variabilité biologique réelle, une erreur de mesure, ou une erreur de saisie des données. Le traitement des outliers, qu'il s'agisse de les conserver, de les exclure ou de les analyser séparément, doit être explicitement décrit et justifié dans les Methods : une exclusion non justifiée ou non rapportée constitue une pratique statistique problématique, développée dans la partie 05 du corpus.

### Percentiles

Les percentiles divisent une distribution ordonnée en cent parts égales. Le 50e percentile correspond à la médiane. Les 25e et 75e percentiles délimitent l'intervalle interquartile. Les percentiles sont particulièrement utiles pour décrire des distributions non normales sans supposer de forme particulière.

## Exemple biomédical

Un article rapporte, dans son tableau 1, la durée de séjour en soins intensifs après une chirurgie cardiaque : moyenne de 6,2 jours, écart-type de 8,4 jours. L'écart-type supérieur à la moyenne, pour une durée qui ne peut être négative, signale une distribution fortement asymétrique, probablement due à quelques patients ayant des séjours très prolongés. Un lecteur critique en déduit que la médiane et l'intervalle interquartile, s'ils étaient rapportés, offriraient une description plus fidèle de la durée de séjour typique, et que tout test statistique ultérieur comparant cette variable entre groupes devrait employer une méthode non paramétrique plutôt qu'un test supposant la normalité, développée dans le chapitre sur les tests paramétriques et non paramétriques.

## Comment le reconnaître dans un article

Le tableau 1, généralement intitulé « baseline characteristics » ou « patient characteristics », rapporte systématiquement les statistiques descriptives des variables étudiées, souvent sous la forme moyenne (écart-type) pour les variables jugées normalement distribuées, ou médiane (intervalle interquartile) pour les variables jugées asymétriques.

## Comment détecter les erreurs associées

Vérifier la cohérence entre le choix de la statistique descriptive rapportée et la nature plausible de la variable. Une moyenne et un écart-type rapportés pour une variable connue pour être fortement asymétrique dans la littérature (durée de séjour, certains biomarqueurs, données d'expression génique non transformées) constitue un signal d'alerte, tout comme un écart-type supérieur à la moyenne pour une variable strictement positive.

## Application pratique

Pour chaque tableau descriptif rencontré, comparez systématiquement l'écart-type rapporté à la moyenne pour les variables ne pouvant être négatives, et évaluez si le choix moyenne/écart-type ou médiane/IQR semble approprié à la nature de chaque variable.

## Erreurs fréquentes

Rapporter systématiquement une moyenne et un écart-type par habitude ou convention, indépendamment de la distribution réelle des données, ce qui peut masquer une asymétrie importante et induire en erreur sur la valeur typique de la variable dans l'échantillon.

## Méthode du chercheur expérimenté

Un chercheur expérimenté ne se contente jamais de lire la valeur centrale rapportée ; il évalue systématiquement, à partir de la mesure de dispersion associée, si cette valeur centrale est un résumé fidèle de la distribution ou si elle risque d'être trompeuse.

## Checklist

- [ ] Le choix entre moyenne/écart-type et médiane/IQR est-il cohérent avec la distribution plausible de chaque variable ?
- [ ] L'écart-type rapporté est-il inférieur à la moyenne pour les variables strictement positives ?
- [ ] Le traitement des valeurs aberrantes est-il explicitement décrit ?
- [ ] Le choix descriptif est-il cohérent avec le choix du test statistique utilisé ultérieurement pour cette variable ?

## Ce qu'il faut retenir

Le choix entre moyenne et médiane comme statistique descriptive n'est pas une question de convention mais une question d'adéquation à la distribution réelle des données. Ce choix a des conséquences directes sur le choix ultérieur des tests statistiques inférentiels.

## Questions d'auto-évaluation

1. Pourquoi un écart-type supérieur à la moyenne pour une variable strictement positive constitue-t-il un signal d'asymétrie ?
2. Dans quelles circonstances la médiane est-elle préférable à la moyenne comme mesure de tendance centrale ?
3. Pourquoi le traitement des valeurs aberrantes doit-il être explicitement justifié dans les Methods ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
