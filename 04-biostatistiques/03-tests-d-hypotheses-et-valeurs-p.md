# Tests d'hypothèses et valeurs p

## Objectifs d'apprentissage

Comprendre précisément ce que mesure une valeur p, comprendre les erreurs de type I et de type II, et savoir éviter les interprétations erronées les plus fréquentes associées à la valeur p dans la littérature biomédicale.

## Pourquoi ce concept est important

La valeur p est probablement la statistique la plus fréquemment mal interprétée dans la littérature scientifique, aussi bien par les auteurs que par les lecteurs. Une mauvaise compréhension de sa signification exacte conduit à des erreurs d'interprétation systématiques, documentées à un point tel que l'American Statistical Association a publié une déclaration officielle pour clarifier son usage correct.

## Comprendre intuitivement

Le test d'hypothèse part d'un principe de réfutation : on suppose d'abord qu'il n'existe aucun effet ou aucune différence réelle (hypothèse nulle), puis on évalue à quel point les données observées seraient surprenantes si cette hypothèse nulle était effectivement vraie. Une valeur p faible signifie que les données observées seraient très surprenantes sous l'hypothèse nulle, ce qui constitue un argument, mais pas une preuve, en faveur de son rejet.

## Définition scientifique

L'hypothèse nulle (H0) postule l'absence d'effet, de différence ou d'association dans la population. L'hypothèse alternative (H1) postule sa présence. La valeur p est la probabilité d'observer des données au moins aussi extrêmes que celles effectivement observées, en supposant que l'hypothèse nulle est vraie.

## Explication approfondie

### Ce que la valeur p mesure réellement

La valeur p répond à la question suivante : si l'hypothèse nulle était vraie, quelle serait la probabilité d'observer un résultat au moins aussi extrême que celui obtenu, uniquement par l'effet du hasard d'échantillonnage. Une valeur p de 0,03 signifie que, sous l'hypothèse d'absence d'effet réel, on observerait un résultat au moins aussi extrême dans 3 % des répétitions théoriques de l'étude.

### Ce que la valeur p ne mesure pas

La valeur p n'est pas la probabilité que l'hypothèse nulle soit vraie. Elle n'est pas non plus la probabilité que le résultat observé soit dû au hasard, formulation fréquente mais incorrecte. Elle n'est pas une mesure de l'ampleur de l'effet : un effet minime peut atteindre une valeur p très faible dans un très grand échantillon, tandis qu'un effet important peut ne pas atteindre la significativité dans un petit échantillon. Elle ne mesure pas non plus la probabilité que le résultat se réplique dans une étude ultérieure.

### Erreur de type I et erreur de type II

L'erreur de type I (notée α) consiste à rejeter à tort l'hypothèse nulle alors qu'elle est vraie, c'est-à-dire à conclure à un effet qui n'existe pas réellement, un faux positif. Le seuil de significativité conventionnel de 0,05 correspond au risque accepté de commettre cette erreur, en moyenne, si l'hypothèse nulle était systématiquement vraie sur un grand nombre de tests répétés. L'erreur de type II (notée β) consiste à ne pas rejeter l'hypothèse nulle alors qu'elle est fausse, c'est-à-dire à ne pas détecter un effet qui existe réellement, un faux négatif. Le complément de β, soit 1-β, est la puissance statistique de l'étude, développée dans le chapitre suivant.

| | H0 vraie dans la réalité | H0 fausse dans la réalité |
|---|---|---|
| Test rejette H0 | Erreur de type I (α), faux positif | Décision correcte |
| Test ne rejette pas H0 | Décision correcte | Erreur de type II (β), faux négatif |

### Le seuil de significativité de 0,05 n'est pas une frontière naturelle

Le seuil conventionnel de 0,05 est une convention historique, pas une propriété mathématique fondamentale séparant un résultat vrai d'un résultat faux. Une valeur p de 0,049 et une valeur p de 0,051 correspondent à des niveaux de preuve statistique presque identiques, malgré leur classification opposée en termes de significativité conventionnelle. Un lecteur critique évite de traiter ce seuil comme une frontière binaire absolue et considère plutôt la valeur p comme une mesure continue de la compatibilité des données avec l'hypothèse nulle.

### Absence de preuve n'est pas preuve d'absence

Un résultat non significatif (« p>0,05 », « no significant association was found ») ne démontre pas l'absence d'effet réel. Il peut simplement refléter une puissance statistique insuffisante pour détecter un effet réel existant, en particulier dans un petit échantillon. Cette distinction, développée dans le chapitre suivant sur la puissance statistique, est une des sources d'erreur d'interprétation les plus fréquentes en lecture critique.

### Test unilatéral et bilatéral

Un test bilatéral (*two-sided test*) évalue la possibilité d'un effet dans les deux directions (augmentation ou diminution). Un test unilatéral (*one-sided test*) n'évalue qu'une direction spécifiée a priori. Le choix d'un test unilatéral, moins conservateur, doit être justifié avant l'analyse et non choisi a posteriori pour obtenir un résultat significatif, une pratique qui relève du p-hacking, développée dans la partie 05 du corpus.

## Exemple biomédical

Une étude compare la réponse tumorale entre deux schémas de chimiothérapie chez quatre-vingts patients, avec une valeur p de 0,06 pour la différence observée. Les auteurs concluent que « aucune différence significative n'a été observée entre les deux schémas ». Un lecteur critique, ayant appris dans ce chapitre que l'absence de significativité ne prouve pas l'absence d'effet, examine alors la taille d'échantillon et la puissance de l'étude, développées dans le chapitre suivant, avant d'accepter la conclusion des auteurs comme une preuve d'équivalence entre les deux traitements plutôt que comme un résultat simplement non concluant.

## Comment le reconnaître dans un article

La valeur p accompagne la quasi-totalité des résultats statistiques rapportés dans les tableaux et le texte des Results, généralement sous la forme « p=0,03 » ou « p<0,001 ».

## Comment détecter les erreurs associées

Les signaux d'alerte fréquents incluent l'interprétation d'une valeur p comme la probabilité que l'hypothèse nulle soit vraie, l'affirmation d'une absence d'effet à partir d'un résultat simplement non significatif sans discussion de la puissance de l'étude, et un traitement binaire rigide du seuil de 0,05 sans considération de la valeur p comme une mesure continue.

## Application pratique

Pour chaque résultat non significatif rencontré dans un article, posez-vous systématiquement la question suivante avant d'accepter une conclusion d'absence d'effet : l'étude disposait-elle d'une puissance suffisante pour détecter un effet d'ampleur cliniquement pertinente si celui-ci existait réellement.

## Erreurs fréquentes

Formuler ou accepter la phrase « la valeur p indique la probabilité que le résultat soit dû au hasard », une reformulation intuitive mais incorrecte de ce que mesure réellement la valeur p.

## Méthode du chercheur expérimenté

Un chercheur expérimenté traite systématiquement la valeur p comme une information parmi d'autres, à interpréter conjointement avec la taille d'effet et l'intervalle de confiance, jamais isolément comme un verdict binaire de vérité ou de fausseté d'une hypothèse.

## Checklist

- [ ] La valeur p est-elle interprétée comme une probabilité conditionnelle sous l'hypothèse nulle, et non comme la probabilité que l'hypothèse nulle soit vraie ?
- [ ] Un résultat non significatif est-il interprété comme non concluant plutôt que comme une preuve d'absence d'effet ?
- [ ] Le choix d'un test unilatéral, le cas échéant, est-il justifié a priori ?
- [ ] La valeur p est-elle interprétée conjointement avec la taille d'effet et l'intervalle de confiance ?

## Ce qu'il faut retenir

La valeur p mesure la compatibilité des données observées avec l'hypothèse nulle, pas la probabilité que cette hypothèse soit vraie, ni l'ampleur d'un effet. Un résultat non significatif ne prouve jamais l'absence d'effet ; il peut simplement refléter un manque de puissance statistique.

## Questions d'auto-évaluation

1. Pourquoi une valeur p de 0,049 et une valeur p de 0,051 ne correspondent-elles pas à des niveaux de preuve fondamentalement différents ?
2. Quelle est la différence entre erreur de type I et erreur de type II ?
3. Pourquoi l'absence de significativité statistique ne constitue-t-elle pas une preuve d'absence d'effet réel ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`, notamment la déclaration de l'American Statistical Association (2016) sur les valeurs p, référence centrale de ce chapitre.
