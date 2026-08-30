# RNA-seq et expression différentielle

## Objectifs d'apprentissage

Comprendre les grandes étapes d'un pipeline d'analyse RNA-seq, savoir identifier dans les Methods les points de vigilance propres à chaque étape, et savoir évaluer la validité d'une analyse d'expression différentielle.

## Pourquoi ce concept est important

Le séquençage de l'ARN (*RNA sequencing*, RNA-seq) est devenu une technique omniprésente en recherche biomédicale, notamment en oncologie, pour caractériser l'activité transcriptionnelle des cellules et des tissus. La complexité du pipeline analytique qui transforme des données de séquençage brutes en une liste de gènes différentiellement exprimés comporte de nombreuses étapes où des choix méthodologiques peuvent substantiellement influencer les résultats finaux.

## Comprendre intuitivement

Le RNA-seq mesure, indirectement à travers le comptage de fragments de séquence, la quantité relative de chaque transcrit présent dans un échantillon. Cette mesure brute doit être corrigée pour de multiples facteurs techniques (profondeur de séquençage, longueur des transcrits, composition en bases) avant de pouvoir être comparée de façon fiable entre échantillons ou entre conditions expérimentales.

## Définition scientifique

L'expression différentielle (*differential expression*) désigne l'identification statistique de gènes dont le niveau d'expression diffère significativement entre deux ou plusieurs conditions comparées, généralement à partir de données de comptage de lectures de séquençage alignées sur le génome ou le transcriptome de référence.

## Explication approfondie

### Les grandes étapes du pipeline RNA-seq

Le pipeline standard d'analyse RNA-seq comprend typiquement les étapes suivantes : le contrôle qualité des lectures brutes de séquençage (*quality control*), le nettoyage des séquences d'adaptateurs et des bases de faible qualité (*trimming*), l'alignement des lectures sur un génome ou transcriptome de référence, ou leur quantification par pseudo-alignement, le comptage du nombre de lectures associées à chaque gène ou transcrit, la normalisation de ces comptages entre échantillons, puis l'analyse statistique d'expression différentielle proprement dite, et enfin souvent une étape d'interprétation biologique par analyse d'enrichissement fonctionnel.

### Contrôle qualité

Le contrôle qualité initial évalue la qualité des séquences brutes obtenues (score de qualité des bases, présence de contamination, duplication excessive de lectures). Des échantillons de qualité insuffisante, non exclus ou non signalés à cette étape, peuvent introduire un bruit substantiel dans les analyses ultérieures, particulièrement problématique s'il n'est pas distribué également entre les groupes comparés.

### Normalisation

La normalisation corrige les comptages bruts de lectures pour des facteurs techniques qui varient entre échantillons indépendamment de la biologie étudiée, principalement la profondeur totale de séquençage (le nombre total de lectures obtenues pour un échantillon donné) et, selon la méthode, la composition en gènes de l'échantillon. Différentes méthodes de normalisation existent, avec des hypothèses sous-jacentes distinctes, et le choix de la méthode doit être rapporté explicitement dans les Methods. Une normalisation inadaptée ou absente peut introduire des différences d'expression artéfactuelles, purement liées à des différences de profondeur de séquençage entre échantillons plutôt qu'à une différence biologique réelle.

### Effets de lot (batch effects)

Les effets de lot désignent des variations techniques systématiques introduites par des facteurs non biologiques liés au traitement des échantillons, tels que la date de préparation des bibliothèques de séquençage, l'opérateur, ou le lot de réactifs utilisé. Lorsque ces facteurs techniques sont confondus avec les groupes biologiques comparés, par exemple si tous les échantillons d'un groupe ont été préparés le même jour et tous les échantillons de l'autre groupe un autre jour, il devient impossible de distinguer statistiquement un effet biologique réel d'un simple effet technique de lot. Ce problème constitue une forme spécifique et particulièrement insidieuse de facteur de confusion, développé dans la partie 03 du corpus, propre au contexte des données omiques à haut débit. Un plan expérimental rigoureux randomise ou équilibre la préparation des échantillons entre les groupes biologiques comparés, précisément pour éviter cette confusion.

### Analyse statistique d'expression différentielle

L'analyse statistique d'expression différentielle repose généralement sur des modèles statistiques spécifiquement adaptés à la nature des données de comptage RNA-seq, qui suivent typiquement une distribution différente d'une distribution normale classique, en particulier une surdispersion (une variance supérieure à ce que prédirait une distribution de Poisson simple pour des données de comptage). Ces modèles produisent, pour chaque gène testé, une estimation de l'ampleur du changement d'expression (le fold change, souvent exprimé en logarithme, log2 fold change) et une valeur p, qui doit impérativement être ajustée pour comparaisons multiples compte tenu du très grand nombre de gènes testés simultanément, comme développé dans la partie 04 du corpus, ce nombre de tests atteignant typiquement plusieurs dizaines de milliers pour l'ensemble du transcriptome.

### Analyse d'enrichissement fonctionnel

Une fois une liste de gènes différentiellement exprimés obtenue, une analyse d'enrichissement fonctionnel évalue si cette liste est statistiquement enrichie en gènes appartenant à certaines voies biologiques ou certaines catégories fonctionnelles connues, par comparaison à ce qui serait attendu par hasard. Cette étape, elle-même une forme de test statistique multiple à travers de nombreuses catégories fonctionnelles simultanément testées, doit également faire l'objet d'une correction pour comparaisons multiples appropriée.

## Exemple biomédical

Une étude compare le transcriptome de tumeurs répondeuses et non répondeuses à une chimiothérapie, avec dix échantillons par groupe, tous préparés et séquencés en deux lots distincts, chaque lot correspondant exactement à un groupe de réponse clinique. Un lecteur critique identifie immédiatement ce plan expérimental comme problématique : tout effet de lot technique est totalement confondu avec le statut de réponse clinique étudié, rendant impossible la distinction entre un signal biologique réel associé à la réponse au traitement et un simple artefact technique lié au lot de préparation, indépendamment de la sophistication de l'analyse statistique appliquée en aval.

## Comment le reconnaître dans un article

Les Methods d'une étude RNA-seq décrivent généralement, dans une sous-section dédiée souvent intitulée « bioinformatics analysis » ou « RNA sequencing and data analysis », les logiciels et versions utilisés à chaque étape, la méthode de normalisation, la méthode statistique d'expression différentielle et la méthode de correction pour comparaisons multiples.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'absence de description de la méthode de normalisation, l'absence de mention explicite d'une correction pour comparaisons multiples pour l'analyse d'expression différentielle, et un plan expérimental où les groupes biologiques comparés coïncident exactement avec un facteur technique identifiable (date de préparation, lot de réactifs).

## Application pratique

Pour toute étude RNA-seq lue, vérifiez la présence de trois éléments essentiels dans les Methods : la méthode de normalisation employée, la méthode statistique d'expression différentielle avec sa correction pour comparaisons multiples, et l'absence de confusion apparente entre facteurs techniques et groupes biologiques comparés.

## Erreurs fréquentes

Ne pas rechercher si les groupes biologiques comparés ont été traités et séquencés de façon équilibrée ou randomisée par rapport aux facteurs techniques potentiels, une omission qui peut invalider silencieusement l'ensemble des résultats d'expression différentielle rapportés.

## Méthode du chercheur expérimenté

Un chercheur expérimenté recherche systématiquement, dans les Methods ou le matériel supplémentaire d'une étude RNA-seq, une information sur le plan de préparation des échantillons (dates, lots) par rapport aux groupes biologiques comparés, avant même d'examiner les résultats d'expression différentielle eux-mêmes.

## Checklist

- [ ] Le contrôle qualité des données brutes de séquençage est-il décrit ?
- [ ] La méthode de normalisation est-elle explicitement rapportée ?
- [ ] Les groupes biologiques comparés sont-ils équilibrés par rapport aux facteurs techniques potentiels (effets de lot) ?
- [ ] Une correction pour comparaisons multiples est-elle appliquée à l'analyse d'expression différentielle et à l'analyse d'enrichissement fonctionnel ?

## Ce qu'il faut retenir

Le pipeline RNA-seq comporte de multiples étapes où des choix méthodologiques peuvent substantiellement influencer les résultats. Les effets de lot, lorsqu'ils sont confondus avec les groupes biologiques comparés, constituent une menace particulièrement insidieuse pour la validité d'une analyse d'expression différentielle, indépendamment de la sophistication de l'analyse statistique appliquée en aval.

## Questions d'auto-évaluation

1. Pourquoi la normalisation est-elle une étape indispensable avant de comparer les niveaux d'expression entre échantillons RNA-seq ?
2. Pourquoi un effet de lot confondu avec le groupe biologique étudié rend-il impossible l'interprétation des résultats d'expression différentielle ?
3. Pourquoi l'analyse d'enrichissement fonctionnel nécessite-t-elle elle-même une correction pour comparaisons multiples ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`, notamment les standards MIAME et MINSEQE pour le rapportage des données d'expression génique et de séquençage.
