# Tests paramétriques et non paramétriques

## Objectifs d'apprentissage

Savoir choisir le test statistique adapté à la nature des données et à la question posée, et savoir reconnaître dans un article un mauvais choix de test au regard des données décrites.

## Pourquoi ce concept est important

Le choix d'un test statistique n'est pas interchangeable : chaque test repose sur des hypothèses précises concernant la distribution des données, leur indépendance et leur nature (continue, catégorielle, ordinale). Un test appliqué en violation de ses hypothèses peut produire des valeurs p invalides, trop optimistes ou trop conservatrices.

## Comprendre intuitivement

Les tests paramétriques supposent que les données suivent une distribution connue, généralement normale, et exploitent cette connaissance pour être plus puissants. Les tests non paramétriques ne font pas cette supposition et travaillent souvent sur les rangs des observations plutôt que sur leurs valeurs brutes, au prix d'une puissance légèrement inférieure lorsque les hypothèses des tests paramétriques sont effectivement satisfaites.

## Définition scientifique

Un test paramétrique repose sur une hypothèse explicite concernant la forme de la distribution des données dans la population, généralement la normalité. Un test non paramétrique, dit aussi test de rangs ou test de distribution libre, ne fait pas cette hypothèse et reste valide sous une gamme plus large de distributions.

## Explication approfondie

### Tableau de correspondance des tests usuels

| Situation | Test paramétrique | Test non paramétrique équivalent |
|---|---|---|
| Comparer deux groupes indépendants | t-test de Student | Test de Mann-Whitney (Wilcoxon rank-sum) |
| Comparer deux mesures appariées | t-test apparié | Test des rangs signés de Wilcoxon |
| Comparer plus de deux groupes indépendants | ANOVA à un facteur | Test de Kruskal-Wallis |
| Comparer deux variables catégorielles | Test du Chi² | Test exact de Fisher (petits effectifs) |
| Association entre deux variables continues | Corrélation de Pearson | Corrélation de Spearman |

### Conditions d'application du t-test et de l'ANOVA

Le t-test de Student compare les moyennes de deux groupes en supposant que les données de chaque groupe suivent approximativement une distribution normale, ou que la taille d'échantillon est suffisamment grande pour que le théorème central limite garantisse une distribution approximativement normale de la moyenne. L'ANOVA (analyse de variance) généralise cette comparaison à plus de deux groupes, en supposant également une homogénéité des variances entre groupes (homoscédasticité). Une violation importante de ces hypothèses, en particulier avec de petits échantillons et une distribution fortement asymétrique, compromet la validité de la valeur p obtenue.

### Le test du Chi² et ses limites

Le test du Chi² évalue l'indépendance entre deux variables catégorielles en comparant les effectifs observés aux effectifs attendus sous l'hypothèse d'indépendance. Sa validité repose sur des effectifs attendus suffisants dans chaque cellule du tableau de contingence, conventionnellement au moins cinq. Lorsque cette condition n'est pas respectée, notamment pour des événements rares ou de petits échantillons, le test exact de Fisher est préférable, car il calcule directement une probabilité exacte sans approximation asymptotique.

### Tests non paramétriques : ce qu'ils testent réellement

Un point souvent mal compris : le test de Mann-Whitney ne compare pas strictement les médianes de deux groupes, contrairement à une idée répandue, mais évalue si les valeurs d'un groupe ont tendance à être systématiquement plus élevées ou plus basses que celles de l'autre groupe, en travaillant sur les rangs de l'ensemble des observations combinées. Cette nuance a une conséquence pratique : un test de Mann-Whitney significatif n'implique pas nécessairement une différence de médiane facilement quantifiable, et les auteurs doivent en principe rapporter séparément les médianes de chaque groupe pour permettre une interprétation quantitative claire.

### Test apparié contre test pour groupes indépendants

Le choix entre un test pour données appariées (comparant deux mesures effectuées sur les mêmes sujets, par exemple avant et après une intervention) et un test pour groupes indépendants (comparant deux groupes distincts de sujets) doit correspondre exactement au design de collecte des données. Utiliser un test pour groupes indépendants sur des données en réalité appariées ignore la corrélation entre les mesures répétées sur un même sujet, ce qui altère la validité de la valeur p obtenue, généralement en la rendant trop conservatrice.

## Exemple biomédical

Un article compare le niveau d'un biomarqueur inflammatoire entre douze patients atteints d'une maladie auto-immune et dix témoins sains, à l'aide d'un t-test de Student, et rapporte une moyenne de 45 avec un écart-type de 60 dans le groupe malade. L'écart-type très supérieur à la moyenne, pour une concentration biologique qui ne peut être négative, suggère une distribution fortement asymétrique, incompatible avec l'hypothèse de normalité du t-test dans un aussi petit échantillon. Un test de Mann-Whitney, ne faisant pas cette hypothèse, aurait été plus approprié dans ce contexte de petit échantillon et de distribution probablement asymétrique.

## Comment le reconnaître dans un article

Le nom du test statistique employé est généralement rapporté dans la sous-section statistique des Methods, et parfois répété dans les légendes de tableaux ou de figures.

## Comment détecter les erreurs associées

Vérifier la cohérence entre la taille de l'échantillon, la distribution plausible de la variable (à partir des statistiques descriptives du chapitre précédent) et le test statistique choisi. Un t-test ou une ANOVA appliqués à un petit échantillon dont l'écart-type dépasse la moyenne, sans justification ni vérification de la normalité mentionnée, constitue un signal d'alerte.

## Application pratique

Pour chaque test statistique rencontré dans un article, vérifiez trois éléments : la nature des données (continue, catégorielle, ordinale), la taille de l'échantillon, et si les auteurs mentionnent avoir vérifié les hypothèses du test employé (normalité, homogénéité des variances).

## Erreurs fréquentes

Employer systématiquement un t-test ou une ANOVA sans jamais vérifier ni mentionner la normalité des données, en particulier dans de petits échantillons où cette hypothèse est la plus susceptible d'être violée et où ses conséquences sur la validité du test sont les plus importantes.

## Méthode du chercheur expérimenté

Un chercheur expérimenté vérifie systématiquement, avant d'accepter un résultat de test paramétrique, si la taille d'échantillon est suffisante pour que le théorème central limite garantisse la robustesse du test malgré une éventuelle non-normalité, ou si les auteurs ont explicitement vérifié cette hypothèse.

## Checklist

- [ ] Le test statistique choisi correspond-il à la nature des variables comparées (continue, catégorielle, ordinale) ?
- [ ] Le test correspond-il au design de collecte des données (groupes indépendants ou mesures appariées) ?
- [ ] La normalité a-t-elle été vérifiée ou raisonnablement supposée compte tenu de la taille d'échantillon ?
- [ ] Les effectifs attendus sont-ils suffisants pour un test du Chi², ou un test de Fisher a-t-il été employé à défaut ?

## Ce qu'il faut retenir

Le choix d'un test statistique doit correspondre à la nature des données, à leur distribution et au design de leur collecte. Un test paramétrique appliqué en violation de ses hypothèses, en particulier dans un petit échantillon à distribution asymétrique, produit des résultats dont la validité est compromise.

## Questions d'auto-évaluation

1. Pourquoi le t-test devient-il plus robuste à la non-normalité lorsque la taille d'échantillon augmente ?
2. Que teste réellement le test de Mann-Whitney, au-delà de la comparaison simple des médianes ?
3. Dans quelles circonstances le test exact de Fisher est-il préférable au test du Chi² ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
