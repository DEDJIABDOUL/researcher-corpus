# Les essais cliniques randomisés

## Objectifs d'apprentissage

Comprendre le principe et la logique de la randomisation, savoir évaluer la qualité méthodologique d'un essai contrôlé randomisé, et connaître les principaux biais et pièges spécifiques à ce design, considéré comme la référence pour établir un effet causal en recherche clinique.

## Pourquoi ce concept est important

L'essai contrôlé randomisé (*randomized controlled trial*, RCT) est le design permettant, en théorie, l'inférence causale la plus solide en recherche clinique, car la randomisation répartit en moyenne également les facteurs de confusion connus et inconnus entre les groupes comparés. Cette solidité théorique ne garantit cependant pas la qualité de tout essai randomisé publié : de nombreux essais présentent des faiblesses d'exécution ou de rapportage qui compromettent leur validité.

## Comprendre intuitivement

Dans un essai contrôlé randomisé, ce n'est pas l'observation qui détermine qui reçoit quelle exposition, mais un tirage au sort. Ce tirage au sort, s'il est correctement réalisé sur un échantillon suffisamment grand, produit des groupes comparables sur toutes les caractéristiques, mesurées ou non, à l'exception de l'intervention étudiée elle-même. Toute différence d'outcome observée entre les groupes peut alors, sous certaines conditions supplémentaires, être attribuée à l'intervention.

## Définition scientifique

Un essai contrôlé randomisé est une étude expérimentale dans laquelle les participants sont assignés par un processus aléatoire à un groupe recevant l'intervention étudiée ou à un ou plusieurs groupes comparateurs (placebo, traitement standard, autre intervention), afin de comparer les outcomes entre les groupes.

## Explication approfondie

### Randomisation

La randomisation (*randomization*) est le processus par lequel l'assignation d'un participant à un groupe est déterminée par le hasard, et non par le chercheur, le clinicien ou le patient. Une randomisation correctement mise en œuvre nécessite une méthode de génération de la séquence aléatoire clairement décrite (par exemple par ordinateur) et une dissimulation de l'assignation (*allocation concealment*) empêchant les investigateurs de connaître ou d'anticiper le groupe d'un participant avant son inclusion, ce qui évite un biais de sélection subtil dans le recrutement.

### Aveugle (blinding)

L'aveugle, ou insu, désigne le fait de dissimuler l'attribution du groupe à certains acteurs de l'étude après la randomisation. Un essai en simple aveugle dissimule l'attribution au participant. Un essai en double aveugle la dissimule également à l'investigateur ou à l'évaluateur de l'outcome. L'aveugle limite deux biais distincts : un biais de performance, lié à une différence de comportement ou de soin apportée selon le groupe connu, et un biais de détection, lié à une évaluation de l'outcome influencée par la connaissance du groupe d'assignation, particulièrement important lorsque l'outcome comporte une part de jugement subjectif.

### Groupe témoin et comparateur

Le groupe témoin (*control group*) reçoit un placebo, l'absence de traitement, ou le traitement de référence actuellement standard, selon le contexte éthique et clinique. Le choix du comparateur détermine directement l'interprétation clinique du résultat : démontrer une supériorité par rapport à un placebo n'a pas la même portée clinique que démontrer une supériorité par rapport au traitement standard actuel.

### Analyse en intention de traiter

L'analyse en intention de traiter (*intention-to-treat*, ITT) analyse tous les participants selon le groupe auquel ils ont été initialement randomisés, indépendamment du traitement qu'ils ont effectivement reçu ou de leur adhérence à ce traitement. Cette approche préserve les bénéfices de la randomisation pour la comparabilité des groupes et reflète mieux l'effet réel d'une stratégie thérapeutique en conditions réelles. L'analyse per-protocole (*per-protocol analysis*), qui n'inclut que les participants ayant strictement suivi le protocole, peut introduire un biais de sélection post-randomisation, car les participants qui restent dans l'analyse ne sont plus nécessairement comparables entre groupes.

### Calcul de la taille d'échantillon a priori

Un essai contrôlé randomisé rigoureux définit, avant le début de l'étude, une taille d'échantillon calculée pour atteindre une puissance statistique suffisante à détecter l'effet minimal jugé cliniquement pertinent sur le critère de jugement principal. Ce calcul, développé dans la partie 04 du corpus, doit être rapporté explicitement dans les Methods, avec les hypothèses utilisées (effet attendu, variance, niveau de significativité, puissance visée).

### Critère de jugement principal et critères secondaires

Le critère de jugement principal (*primary endpoint*) est l'outcome sur lequel repose le calcul de puissance et la conclusion principale de l'essai. Les critères secondaires (*secondary endpoints*) sont explorés à titre complémentaire, avec une puissance statistique généralement non garantie et un risque accru de faux positif en l'absence de correction pour les comparaisons multiples, développée dans la partie 04 du corpus.

## Exemple biomédical

Un essai de phase III compare un nouveau traitement anticoagulant au traitement de référence chez des patients atteints de fibrillation atriale, avec pour critère de jugement principal la survenue d'un accident vasculaire cérébral à deux ans. L'essai est randomisé en double aveugle, avec dissimulation de l'assignation par un système centralisé, et une taille d'échantillon calculée pour détecter une réduction relative du risque de vingt pour cent avec une puissance de quatre-vingts pour cent. L'analyse principale est réalisée en intention de traiter. Un lecteur critique vérifie chacun de ces éléments avant d'accepter la conclusion de non-infériorité ou de supériorité revendiquée par les auteurs, et examine si une analyse en sous-groupe non pré-spécifiée n'est pas présentée comme un résultat principal dans l'abstract.

## Comment le reconnaître dans un article

La méthode de randomisation, la dissimulation de l'assignation, le niveau d'aveugle, le comparateur, le critère de jugement principal et le calcul de taille d'échantillon sont décrits dans la section Methods, généralement dans des sous-sections dédiées. Le diagramme de flux CONSORT, en début de Results, retrace le devenir de chaque participant randomisé.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'absence de description de la méthode de génération de la séquence aléatoire ou de la dissimulation de l'assignation, l'absence d'aveugle sans justification éthique ou pratique claire, une analyse per-protocole présentée comme analyse principale sans justification, et la mise en avant, dans l'abstract, d'un résultat significatif sur un critère secondaire alors que le critère principal n'atteint pas la significativité.

## Application pratique

Pour tout essai contrôlé randomisé lu, vérifiez explicitement la présence des cinq éléments suivants : méthode de randomisation décrite, dissimulation de l'assignation décrite, niveau d'aveugle précisé, analyse en intention de traiter comme analyse principale, calcul de taille d'échantillon a priori rapporté.

## Erreurs fréquentes

Assimiler la simple mention du mot « randomized » dans le titre à la garantie d'une randomisation rigoureusement conduite, sans vérifier la méthode effective de génération de la séquence et de dissimulation de l'assignation, deux étapes distinctes et toutes deux nécessaires à la validité de la randomisation.

## Méthode du chercheur expérimenté

Un chercheur expérimenté distingue toujours la randomisation elle-même, qui répartit également les facteurs de confusion entre les groupes, de la dissimulation de l'assignation, qui empêche un biais de sélection dans le recrutement des participants avant même la randomisation. Un essai peut être correctement randomisé tout en souffrant d'une dissimulation d'assignation insuffisante, ce qui compromet néanmoins sa validité.

## Checklist

- [ ] La méthode de génération de la séquence de randomisation est-elle décrite ?
- [ ] La dissimulation de l'assignation est-elle décrite et adéquate ?
- [ ] Le niveau d'aveugle est-il précisé et justifié ?
- [ ] L'analyse principale est-elle réalisée en intention de traiter ?
- [ ] Le calcul de taille d'échantillon a priori est-il rapporté avec ses hypothèses ?
- [ ] Le critère de jugement principal est-il clairement distingué des critères secondaires dans les résultats et l'abstract ?

## Ce qu'il faut retenir

La randomisation, la dissimulation de l'assignation et l'aveugle sont trois éléments méthodologiques distincts, chacun protégeant contre un biais spécifique. La qualité d'un essai contrôlé randomisé se juge sur la présence explicite et la rigueur de chacun de ces éléments, pas sur la seule présence du mot « randomized » dans le titre.

## Questions d'auto-évaluation

1. Quelle différence sépare la randomisation de la dissimulation de l'assignation ?
2. Pourquoi l'analyse en intention de traiter est-elle généralement préférée à l'analyse per-protocole comme analyse principale ?
3. Pourquoi la mise en avant d'un résultat significatif sur un critère secondaire, alors que le critère principal est non significatif, constitue-t-elle un signal d'alerte ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`, notamment la guideline CONSORT, référence de rapportage des essais contrôlés randomisés.
