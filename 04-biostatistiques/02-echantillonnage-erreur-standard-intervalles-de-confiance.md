# Échantillonnage, erreur standard et intervalles de confiance

## Objectifs d'apprentissage

Comprendre la différence entre écart-type et erreur standard, comprendre ce que représente réellement un intervalle de confiance, et savoir l'utiliser pour juger la précision d'un résultat, au-delà de sa seule significativité statistique.

## Pourquoi ce concept est important

L'intervalle de confiance est probablement l'outil statistique le plus informatif et le plus systématiquement sous-exploité par les lecteurs d'articles scientifiques. Il contient à la fois une information sur l'ampleur de l'effet et sur la précision de son estimation, deux informations qu'une valeur p seule ne fournit pas.

## Comprendre intuitivement

Un échantillon ne donne jamais accès à la valeur exacte d'un paramètre dans la population entière (une moyenne, une proportion, un risque relatif), seulement à une estimation, sujette à une variabilité d'échantillonnage. Si l'on répétait l'étude un grand nombre de fois sur des échantillons différents issus de la même population, l'estimation obtenue varierait à chaque fois. L'erreur standard quantifie cette variabilité attendue, et l'intervalle de confiance en tire une plage de valeurs plausibles pour le paramètre réel.

## Définition scientifique

L'erreur standard (*standard error*, SE) est l'écart-type de la distribution d'échantillonnage d'un estimateur, c'est-à-dire une mesure de la variabilité attendue de cet estimateur d'un échantillon à l'autre. L'intervalle de confiance à un niveau donné, le plus souvent 95 %, est une plage de valeurs construite à partir de l'estimation et de son erreur standard, telle que, sur un grand nombre de répétitions théoriques de l'étude, cette procédure produirait un intervalle contenant la valeur réelle du paramètre dans la proportion de cas correspondant au niveau de confiance choisi.

## Explication approfondie

### Écart-type contre erreur standard

L'écart-type décrit la dispersion des observations individuelles dans l'échantillon. L'erreur standard décrit la précision de l'estimation d'un paramètre, typiquement la moyenne de cet échantillon. Pour une moyenne, l'erreur standard se calcule ainsi :

$$SE = \frac{s}{\sqrt{n}}$$

où s est l'écart-type de l'échantillon et n sa taille. Cette formule montre que l'erreur standard diminue lorsque la taille de l'échantillon augmente, contrairement à l'écart-type, qui reste stable et reflète une propriété biologique de la population, indépendante de la taille de l'échantillon. Confondre ces deux notions est une erreur fréquente : un écart-type large ne signifie pas une estimation imprécise, il signifie une population intrinsèquement variable ; une erreur standard large, en revanche, signifie effectivement une estimation imprécise.

### Construction de l'intervalle de confiance

Pour une estimation approximativement normalement distribuée, l'intervalle de confiance à 95 % se construit ainsi :

$$IC_{95\%} = \bar{x} \pm 1{,}96 \times SE$$

Le coefficient 1,96 correspond au quantile de la loi normale centrée réduite laissant 2,5 % de probabilité dans chaque queue de la distribution, pour un intervalle bilatéral à 95 % de confiance.

### Interprétation correcte d'un intervalle de confiance

L'interprétation rigoureuse d'un intervalle de confiance à 95 % est la suivante : si l'on répétait l'étude un grand nombre de fois sur des échantillons différents issus de la même population, environ 95 % des intervalles ainsi construits contiendraient la vraie valeur du paramètre. Cette interprétation porte sur la procédure de construction de l'intervalle, pas sur l'intervalle particulier obtenu dans une étude donnée : il est incorrect, au sens strict de l'approche fréquentiste, d'affirmer qu'il y a 95 % de probabilité que la vraie valeur se trouve dans cet intervalle spécifique. Cette nuance technique importe moins en pratique de lecture critique que l'usage suivant, bien plus utile : plus l'intervalle est étroit, plus l'estimation est précise ; plus il est large, plus l'incertitude autour de l'estimation est grande, indépendamment de sa significativité statistique.

### La largeur de l'intervalle comme information indépendante de la valeur p

Deux études peuvent rapporter un même effet ponctuel avec des intervalles de confiance de largeurs très différentes selon la taille de leur échantillon. Un intervalle de confiance étroit rapporté par une grande étude apporte une information de précision bien supérieure à un intervalle large rapporté par une petite étude, même si les deux atteignent la significativité statistique. Un lecteur qui ne regarde que la significativité (« p<0,05 ») sans regarder la largeur de l'intervalle perd une information essentielle sur la fiabilité pratique de l'estimation.

### Intervalle de confiance et significativité statistique

Pour une mesure d'effet dont la valeur nulle correspond à l'absence d'effet, comme un odds ratio ou un hazard ratio dont la valeur nulle est 1, ou une différence de moyennes dont la valeur nulle est 0, l'intervalle de confiance à 95 % permet de lire directement la significativité au seuil conventionnel de 5 % : si l'intervalle exclut la valeur nulle, le résultat est significatif à ce seuil ; s'il l'inclut, il ne l'est pas. Cette équivalence est utile pour vérifier rapidement la cohérence entre une valeur p rapportée et l'intervalle de confiance qui l'accompagne.

## Exemple biomédical

Une étude rapporte un hazard ratio de récidive tumorale de 0,65 avec un intervalle de confiance à 95 % de 0,63 à 0,67 dans une cohorte de dix mille patients, et une autre étude rapporte un hazard ratio de 0,65 avec un intervalle de confiance à 95 % de 0,30 à 1,40 dans une cohorte de quatre-vingts patients. Les deux études rapportent la même estimation ponctuelle d'effet, mais la première offre une précision considérablement supérieure. La seconde étude, dont l'intervalle inclut la valeur 1, n'atteint d'ailleurs pas la significativité statistique conventionnelle, malgré une estimation ponctuelle identique à celle de la première étude.

## Comment le reconnaître dans un article

L'intervalle de confiance est généralement rapporté entre parenthèses à côté de chaque estimation d'effet dans les tableaux de résultats, sous la forme « HR 0,65 (95% CI 0,63-0,67) » ou une notation similaire.

## Comment détecter les erreurs associées

Un signal d'alerte est la présence d'une valeur p sans intervalle de confiance associé, qui prive le lecteur d'une information sur la précision de l'estimation. Un autre signal est une discussion qui met l'accent sur la significativité statistique d'un résultat sans mentionner la largeur, potentiellement très importante, de son intervalle de confiance.

## Application pratique

Pour chaque résultat chiffré important rencontré dans un article, évaluez systématiquement la largeur de son intervalle de confiance, indépendamment de sa significativité statistique, et posez-vous la question suivante : cette estimation est-elle suffisamment précise pour orienter une décision clinique ou de recherche.

## Erreurs fréquentes

Confondre l'écart-type, qui décrit la variabilité biologique de la population, et l'erreur standard, qui décrit la précision de l'estimation d'un paramètre, ce qui conduit à mal interpréter la précision réelle d'un résultat.

## Méthode du chercheur expérimenté

Un chercheur expérimenté regarde systématiquement la largeur de l'intervalle de confiance avant de regarder la valeur p, car cette largeur lui donne immédiatement une indication de la précision de l'étude, une information que la valeur p seule ne fournit pas.

## Checklist

- [ ] Un intervalle de confiance accompagne-t-il chaque estimation d'effet importante ?
- [ ] La largeur de cet intervalle a-t-elle été évaluée, indépendamment de sa significativité ?
- [ ] L'écart-type et l'erreur standard n'ont-ils pas été confondus dans la description des données ?
- [ ] La cohérence entre la valeur p rapportée et l'intervalle de confiance a-t-elle été vérifiée ?

## Ce qu'il faut retenir

L'intervalle de confiance apporte une information sur la précision d'une estimation que la valeur p seule ne fournit pas. Un résultat statistiquement significatif accompagné d'un intervalle de confiance large reste une estimation imprécise, à interpréter avec prudence.

## Questions d'auto-évaluation

1. Quelle est la différence entre écart-type et erreur standard, et pourquoi cette distinction importe-t-elle en lecture critique ?
2. Que signifie précisément, au sens fréquentiste, un intervalle de confiance à 95 % ?
3. Pourquoi deux études rapportant la même estimation ponctuelle d'effet peuvent-elles ne pas être équivalentes en termes d'information apportée ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`, notamment la déclaration de l'American Statistical Association sur l'usage et l'interprétation des valeurs p et des mesures d'incertitude associées.
