# Puissance statistique et taille d'effet

## Objectifs d'apprentissage

Comprendre ce que représente la puissance statistique d'une étude, savoir évaluer si une taille d'échantillon est adaptée à l'objectif de l'étude, et savoir distinguer systématiquement significativité statistique et taille d'effet cliniquement ou biologiquement pertinente.

## Pourquoi ce concept est important

Une étude sous-puissante risque de ne pas détecter un effet réel, produisant un faux négatif, tandis qu'une étude avec un échantillon très large peut détecter comme statistiquement significatif un effet d'ampleur négligeable en pratique. Ces deux situations, opposées mais également fréquentes dans la littérature, ne peuvent être évaluées correctement qu'en distinguant la puissance statistique et la taille d'effet.

## Comprendre intuitivement

La puissance statistique répond à la question suivante, avant même la réalisation de l'étude : si un effet réel d'une certaine ampleur existe, quelle est la probabilité que cette étude, compte tenu de sa taille d'échantillon, parvienne à le détecter. La taille d'effet répond à une question différente, une fois les données observées : quelle est l'ampleur réelle de la différence ou de l'association mesurée, indépendamment de sa significativité statistique.

## Définition scientifique

La puissance statistique (*statistical power*) est la probabilité de rejeter correctement l'hypothèse nulle lorsque l'hypothèse alternative est vraie, c'est-à-dire de détecter un effet réel d'une ampleur donnée, s'il existe. Elle est égale à 1 moins le risque d'erreur de type II (1-β). La taille d'effet (*effect size*) est une mesure quantifiant l'ampleur d'une différence ou d'une association, indépendamment de la taille de l'échantillon et de la significativité statistique.

## Explication approfondie

### Les quatre déterminants de la puissance statistique

La puissance d'une étude dépend de quatre éléments interreliés : la taille de l'échantillon, l'ampleur de l'effet réel que l'on cherche à détecter, la variabilité des données, et le seuil de significativité choisi (α). Toutes choses égales par ailleurs, la puissance augmente avec la taille de l'échantillon, avec l'ampleur de l'effet réel, diminue avec la variabilité des données, et augmente si l'on tolère un seuil de significativité moins strict.

### Le calcul de taille d'échantillon a priori

Un essai clinique rigoureux calcule, avant le début de l'étude, la taille d'échantillon nécessaire pour atteindre une puissance cible, conventionnellement 80 % ou 90 %, afin de détecter un effet minimal jugé cliniquement pertinent, avec un seuil de significativité fixé, généralement 5 %. Ce calcul nécessite une hypothèse sur la variabilité attendue des données, souvent tirée d'études pilotes ou de la littérature existante. L'absence de ce calcul a priori, ou son absence de justification explicite, est un signal de faiblesse méthodologique important, en particulier pour un essai contrôlé randomisé.

### Sous-puissance et ses conséquences en lecture critique

Une étude sous-puissante (*underpowered*) a une probabilité insuffisante de détecter un effet réel d'ampleur cliniquement pertinente. Dans une telle étude, un résultat non significatif ne permet pas de conclure à l'absence d'effet, comme développé au chapitre précédent : il peut simplement refléter l'incapacité de l'étude à détecter un effet qui existe pourtant réellement. Ce problème est particulièrement fréquent dans les études explorant des associations en sous-groupes ou des outcomes rares, où l'échantillon disponible est souvent insuffisant par rapport à l'ampleur d'effet réellement recherchée.

### Mesures usuelles de taille d'effet

Pour la comparaison de deux moyennes, le d de Cohen standardise la différence observée par l'écart-type des données :

$$d = \frac{\bar{x}_1 - \bar{x}_2}{s_{pooled}}$$

Des repères conventionnels, à utiliser avec prudence et en tenant compte du contexte biologique ou clinique spécifique, considèrent un d autour de 0,2 comme petit, autour de 0,5 comme modéré, et autour de 0,8 comme grand. Pour les associations entre variables catégorielles, les mesures de taille d'effet usuelles sont l'odds ratio, le risque relatif ou le hazard ratio eux-mêmes, développés dans les chapitres suivants, qui quantifient déjà directement l'ampleur de l'association.

### Pourquoi une grande étude peut rendre un effet négligeable significatif

Dans une étude comportant un très grand nombre de sujets, même une différence d'ampleur biologiquement ou cliniquement négligeable peut atteindre la significativité statistique, car la puissance de détection augmente mécaniquement avec la taille de l'échantillon. Un lecteur critique doit systématiquement se demander, face à un résultat significatif issu d'un très grand échantillon, si la taille d'effet rapportée est suffisamment importante pour justifier un intérêt clinique ou biologique réel, indépendamment de sa significativité statistique.

### La distinction fondamentale entre significativité statistique et pertinence clinique ou biologique

Ce point, déjà évoqué dans plusieurs chapitres précédents, mérite d'être formalisé ici : la significativité statistique répond à la question de savoir si un effet observé est probablement différent de zéro, tandis que la pertinence clinique ou biologique répond à la question de savoir si cet effet, quelle que soit sa réalité statistique, est suffisamment important pour justifier une action, une décision thérapeutique, ou un changement de compréhension biologique. Ces deux questions sont indépendantes, et une lecture critique rigoureuse les traite systématiquement comme telles.

## Exemple biomédical

Un essai clinique compare deux traitements antihypertenseurs chez douze mille patients et rapporte une différence de pression artérielle systolique moyenne de 1,2 mmHg, avec une valeur p inférieure à 0,001. Un lecteur non formé pourrait conclure à un bénéfice cliniquement important en raison de la forte significativité statistique. Un lecteur critique reconnaît que la significativité extrême dans ce cas résulte principalement de la très grande taille d'échantillon, et que la différence de 1,2 mmHg, en valeur absolue, est probablement en deçà du seuil considéré comme cliniquement pertinent dans la prise en charge de l'hypertension, indépendamment de sa très forte significativité statistique.

## Comment le reconnaître dans un article

Le calcul de taille d'échantillon a priori figure généralement dans une sous-section dédiée des Methods pour les essais cliniques, précisant les hypothèses utilisées (effet minimal cliniquement pertinent, variabilité attendue, puissance visée, seuil de significativité). La taille d'effet figure dans les Results, parfois explicitement (d de Cohen, différence de moyennes standardisée), parfois implicitement à travers la mesure d'effet rapportée (odds ratio, hazard ratio, différence de moyennes brute).

## Comment détecter les erreurs associées

Un signal d'alerte est l'absence de calcul de taille d'échantillon a priori dans un essai clinique, ou un résultat significatif mis en avant sans discussion de la taille d'effet réelle, en particulier dans une étude portant sur un très grand nombre de sujets.

## Application pratique

Pour tout résultat significatif rencontré, en particulier issu d'un grand échantillon, calculez ou estimez mentalement la taille d'effet réelle et demandez-vous si elle atteindrait un seuil de pertinence clinique ou biologique dans le domaine concerné, indépendamment de sa valeur p.

## Erreurs fréquentes

Assimiler une valeur p très faible (p<0,001) à un effet nécessairement important, alors qu'une valeur p extrêmement faible peut résulter d'une très grande taille d'échantillon associée à un effet minime.

## Méthode du chercheur expérimenté

Un chercheur expérimenté demande systématiquement, avant de juger un résultat statistiquement significatif, deux chiffres distincts : l'ampleur réelle de l'effet et la taille de l'échantillon ayant permis de le détecter, car ces deux chiffres ensemble renseignent bien mieux sur la pertinence pratique du résultat que la seule valeur p.

## Checklist

- [ ] Un calcul de taille d'échantillon a priori est-il rapporté pour les essais cliniques ?
- [ ] La taille d'effet est-elle rapportée explicitement, en plus de la significativité statistique ?
- [ ] Un résultat non significatif est-il interprété en tenant compte de la puissance probable de l'étude ?
- [ ] Un résultat très significatif issu d'un grand échantillon est-il évalué en tenant compte de l'ampleur réelle de l'effet ?

## Ce qu'il faut retenir

Puissance statistique et taille d'effet répondent à deux questions différentes et complémentaires : la première concerne la capacité de l'étude à détecter un effet réel, la seconde concerne l'ampleur réelle de cet effet. Une lecture critique rigoureuse ne juge jamais un résultat sur la seule base de sa significativité statistique.

## Questions d'auto-évaluation

1. Quels sont les quatre déterminants de la puissance statistique d'une étude ?
2. Pourquoi un résultat non significatif dans une étude sous-puissante ne permet-il pas de conclure à l'absence d'effet ?
3. Pourquoi une très grande taille d'échantillon peut-elle rendre statistiquement significatif un effet cliniquement négligeable ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
