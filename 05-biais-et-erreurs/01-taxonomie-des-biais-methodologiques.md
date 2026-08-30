# Taxonomie des biais méthodologiques

## Objectifs d'apprentissage

Disposer d'une classification opérationnelle des principaux biais rencontrés dans la littérature biomédicale, savoir les repérer à partir de signaux d'alerte précis dans un article, et connaître la stratégie de prévention associée à chacun.

## Pourquoi ce concept est important

Un biais est une erreur systématique, distincte d'une erreur aléatoire, qui pousse une estimation dans une direction particulière et ne peut être corrigée par la seule augmentation de la taille de l'échantillon. Contrairement à l'imprécision statistique, qui se réduit avec un échantillon plus grand, un biais persiste et peut même devenir plus visible et plus trompeur dans un échantillon de grande taille, où son ampleur apparente devient statistiquement très significative.

## Comprendre intuitivement

Une erreur aléatoire disperse les résultats de façon imprévisible autour de la valeur réelle, sans favoriser systématiquement une direction. Un biais, à l'inverse, déplace systématiquement les résultats dans une direction particulière, de façon reproductible d'une répétition à l'autre de l'étude tant que la source du biais reste présente.

## Définition scientifique

Un biais (*bias*) est une erreur systématique dans la conception, la conduite, l'analyse ou l'interprétation d'une étude, qui produit une estimation s'écartant systématiquement de la valeur réelle du paramètre étudié.

## Explication approfondie

### Biais de sélection

Le biais de sélection (*selection bias*) survient lorsque le processus de sélection des sujets de l'étude introduit une association artificielle entre exposition et outcome, ou déforme la représentativité de l'échantillon par rapport à la population cible. Un cas classique est le biais du travailleur en bonne santé (*healthy worker effect*) en épidémiologie occupationnelle, où les travailleurs exposés professionnellement sont, par construction, en meilleure santé initiale que la population générale, ce qui peut masquer un effet délétère réel de l'exposition étudiée.

### Biais de mesure et biais d'information

Le biais de mesure, ou biais d'information (*information bias*, *measurement bias*), survient lorsque l'exposition ou l'outcome sont mesurés de façon différentielle ou inexacte selon le groupe étudié. Un instrument de mesure imprécis mais appliqué de façon identique aux deux groupes comparés introduit généralement une atténuation de l'association observée vers l'absence d'effet, tandis qu'une mesure différentielle entre groupes peut créer ou exagérer une association qui n'existe pas réellement.

### Biais de rappel

Le biais de rappel (*recall bias*) est une forme de biais de mesure fréquente dans les études cas-témoins, où les sujets atteints d'une condition se souviennent différemment de leur exposition passée que les témoins non atteints, souvent parce que la maladie elle-même incite à rechercher rétrospectivement une explication à sa survenue.

### Biais de classification

Le biais de classification (*misclassification bias*) survient lorsque des sujets sont incorrectement classés en termes d'exposition ou d'outcome. On distingue la classification erronée non différentielle, qui affecte les groupes de façon égale et tend généralement à atténuer l'association observée vers l'absence d'effet, de la classification erronée différentielle, qui affecte les groupes de façon inégale et peut biaiser l'association observée dans n'importe quelle direction.

### Biais de confirmation

Le biais de confirmation (*confirmation bias*), bien que classiquement décrit comme un biais cognitif du chercheur plutôt que purement méthodologique, se manifeste méthodologiquement par une tendance à privilégier les analyses, les sous-groupes ou les interprétations confirmant une hypothèse préexistante, au détriment d'une exploration équilibrée des données.

### Biais de publication

Le biais de publication (*publication bias*), déjà introduit dans la partie 03 du corpus, désigne la tendance des études aux résultats positifs ou significatifs à être publiées plus fréquemment que les études aux résultats négatifs, faussant la représentation de l'ensemble des preuves disponibles dans la littérature accessible.

### Biais du survivant

Le biais du survivant (*survivorship bias*) survient lorsque l'analyse ne porte que sur les sujets ayant survécu jusqu'à un certain point de l'étude ou du processus étudié, ignorant systématiquement ceux qui n'ont pas survécu ou qui ont été perdus en cours de route, ce qui peut donner une image trompeuse des facteurs associés à la survie ou au succès.

### Biais de vérification et biais de spectre

Le biais de vérification (*verification bias*, ou *workup bias*) survient dans les études diagnostiques lorsque la décision de vérifier le diagnostic réel par un test de référence dépend du résultat du test index évalué, ce qui biaise l'estimation de sa sensibilité et de sa spécificité. Le biais de spectre (*spectrum bias*) survient lorsque la performance d'un test diagnostique est évaluée sur une population dont la sévérité ou la distribution de la maladie diffère de la population dans laquelle le test sera réellement utilisé en pratique.

### Biais d'attrition

Le biais d'attrition (*attrition bias*) survient lorsque les sujets perdus de vue au cours du suivi d'une étude diffèrent systématiquement des sujets restant dans l'analyse, en particulier si cette perte de vue est liée à l'exposition ou à l'outcome étudié.

### Tableau de synthèse

| Biais | Où il apparaît | Signal d'alerte typique |
|---|---|---|
| Sélection | Recrutement des sujets | Diagramme de flux absent ou incomplet, source de population non représentative |
| Mesure / information | Collecte des données | Méthode de mesure non standardisée ou différente selon le groupe |
| Rappel | Étude cas-témoins | Exposition mesurée par déclaration rétrospective |
| Classification | Définition de l'exposition ou de l'outcome | Définition opérationnelle vague ou instrument imprécis |
| Confirmation | Analyse et interprétation | Analyses en sous-groupes multiples, absence de plan d'analyse pré-spécifié |
| Publication | Synthèse de la littérature | Absence d'évaluation dans une méta-analyse, littérature grise non recherchée |
| Survivant | Sélection de l'échantillon analysé | Population d'analyse restreinte aux sujets ayant atteint un certain stade |
| Vérification / spectre | Études diagnostiques | Test de référence non appliqué systématiquement, population d'évaluation non représentative |
| Attrition | Suivi longitudinal | Taux de perdus de vue élevé, non comparé entre groupes |

## Exemple biomédical

Une étude cas-témoins évalue l'association entre exposition à un pesticide agricole pendant la grossesse et malformations congénitales, en interrogeant rétrospectivement les mères sur leur exposition. Les mères d'enfants atteints de malformations, ayant cherché une explication à cet événement marquant, se souviennent et rapportent probablement leur exposition passée de façon plus complète et plus précise que les mères d'enfants sans malformation, un biais de rappel classique qui peut créer ou exagérer une association apparente entre exposition et malformation, indépendamment de toute relation causale réelle.

## Comment le reconnaître dans un article

Chaque type de biais laisse des signaux repérables dans les Methods : la source de recrutement des sujets pour le biais de sélection, la méthode de mesure de l'exposition et de l'outcome pour le biais de mesure et de classification, le taux et la comparabilité des perdus de vue pour le biais d'attrition.

## Comment détecter les erreurs associées

Le signal le plus général et le plus utile est l'absence de discussion des biais potentiels dans la section Limitations d'un article dont le design est manifestement exposé à un ou plusieurs des biais listés ci-dessus, ce qui suggère soit un manque de rigueur méthodologique, soit une minimisation délibérée des faiblesses de l'étude.

## Application pratique

Pour chaque étude lue, identifiez le design employé, puis parcourez systématiquement le tableau de synthèse ci-dessus pour évaluer, un par un, si chaque type de biais constitue une menace plausible pour la validité de cette étude spécifique.

## Erreurs fréquentes

Considérer qu'une grande taille d'échantillon protège contre les biais, alors qu'elle protège uniquement contre l'imprécision liée au hasard d'échantillonnage. Un biais systématique persiste et peut même devenir statistiquement très significatif dans un grand échantillon, sans que cela ne le rende pour autant moins problématique.

## Méthode du chercheur expérimenté

Un chercheur expérimenté ne se contente jamais de la liste de limites explicitement reconnues par les auteurs dans leur discussion ; il évalue systématiquement, de façon indépendante, chaque type de biais potentiellement pertinent compte tenu du design de l'étude, y compris ceux que les auteurs n'ont pas mentionnés.

## Checklist

- [ ] La source de recrutement des sujets a-t-elle été évaluée pour un biais de sélection potentiel ?
- [ ] La méthode de mesure de l'exposition et de l'outcome est-elle standardisée et identique entre groupes comparés ?
- [ ] Le taux de perdus de vue est-il rapporté et comparé entre groupes ?
- [ ] Les biais potentiels non mentionnés par les auteurs ont-ils été évalués indépendamment ?

## Ce qu'il faut retenir

Un biais est une erreur systématique qui ne se corrige pas par l'augmentation de la taille de l'échantillon. Chaque design d'étude est exposé à des types de biais spécifiques et prévisibles, qu'un lecteur critique doit évaluer systématiquement, indépendamment de ce que les auteurs reconnaissent explicitement.

## Questions d'auto-évaluation

1. Pourquoi un biais systématique ne se corrige-t-il pas par l'augmentation de la taille de l'échantillon, contrairement à l'imprécision statistique ?
2. Quelle est la différence entre une classification erronée non différentielle et différentielle, et pourquoi cette distinction importe-t-elle pour la direction du biais produit ?
3. Pourquoi le biais du travailleur en bonne santé peut-il masquer un effet délétère réel d'une exposition professionnelle ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
