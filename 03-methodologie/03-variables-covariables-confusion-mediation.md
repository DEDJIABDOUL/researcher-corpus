# Variables, covariables, confusion et médiation

## Objectifs d'apprentissage

Distinguer précisément variable indépendante, variable dépendante, covariable, facteur de confusion, médiateur et modificateur d'effet, et savoir repérer chacun de ces rôles dans le design et l'analyse d'une étude.

## Pourquoi ce concept est important

La qualité d'une étude dépend directement de la clarté avec laquelle ses auteurs ont identifié le rôle de chaque variable. Une confusion entre ces rôles, en particulier entre facteur de confusion et médiateur, conduit à des erreurs d'analyse qui biaisent l'estimation de l'effet étudié, dans un sens ou dans l'autre.

## Comprendre intuitivement

Une étude cherche généralement à établir si une variable (l'exposition, le traitement, le facteur étudié) est liée à une autre (l'outcome, le résultat mesuré). Entre les deux se trouve souvent un réseau d'autres variables qui peuvent soit fausser cette relation (les facteurs de confusion), soit expliquer le mécanisme par lequel elle opère (les médiateurs), soit modifier son intensité selon le contexte (les modificateurs d'effet).

## Définition scientifique

La variable indépendante, ou exposition, est la variable dont on étudie l'effet supposé (*exposure*, *independent variable*, *predictor*). La variable dépendante, ou outcome, est le résultat que l'on cherche à expliquer (*dependent variable*, *outcome*). Une covariable (*covariate*) est toute autre variable mesurée et potentiellement incluse dans l'analyse. Un facteur de confusion (*confounder*) est une covariable associée à la fois à l'exposition et à l'outcome, sans être sur le chemin causal entre les deux, et dont l'omission biaise l'estimation de l'effet de l'exposition. Un médiateur (*mediator*) est une variable qui se situe sur le chemin causal entre l'exposition et l'outcome, expliquant en partie ou en totalité comment l'exposition produit son effet. Un modificateur d'effet (*effect modifier*), à ne pas confondre avec un facteur de confusion, est une variable qui modifie l'intensité ou la direction de l'association entre exposition et outcome selon son propre niveau, ce qui correspond statistiquement à une interaction.

## Explication approfondie

### Le critère distinctif entre confusion et médiation

La distinction entre facteur de confusion et médiateur repose sur la position causale de la variable, non sur sa simple association statistique avec l'exposition et l'outcome. Un facteur de confusion précède l'exposition dans le temps et influence indépendamment l'exposition et l'outcome. Un médiateur se situe après l'exposition et avant l'outcome, sur le chemin causal supposé. Ajuster statistiquement pour un facteur de confusion est nécessaire pour obtenir une estimation non biaisée de l'effet de l'exposition. Ajuster pour un médiateur, en revanche, est une erreur si l'objectif est d'estimer l'effet total de l'exposition, car cet ajustement supprime, en tout ou partie, l'effet que l'on cherche justement à mesurer.

### Exemple illustrant la distinction

Considérons l'étude d'une association entre activité physique et risque cardiovasculaire. L'âge est un facteur de confusion classique : il influence à la fois le niveau d'activité physique et le risque cardiovasculaire, sans être la conséquence de l'un ni la cause directe de l'autre au sens du mécanisme étudié. L'indice de masse corporelle, en revanche, peut être considéré comme un médiateur partiel : l'activité physique influence l'indice de masse corporelle, qui influence à son tour le risque cardiovasculaire. Ajuster pour l'âge est approprié et nécessaire. Ajuster pour l'indice de masse corporelle, si l'objectif est d'estimer l'effet total de l'activité physique sur le risque cardiovasculaire, retirerait de l'estimation une partie de l'effet réel, celui qui passe par la modification de l'indice de masse corporelle.

### Modification d'effet et interaction statistique

Un modificateur d'effet ne biaise pas l'estimation globale de l'effet ; il indique que cet effet n'est pas homogène dans la population étudiée. Par exemple, l'effet d'un traitement anticancéreux peut être plus marqué chez les patients porteurs d'un certain biomarqueur que chez les patients non porteurs. Statistiquement, cela se traduit par un terme d'interaction significatif entre le traitement et le biomarqueur dans le modèle. La détection et l'interprétation correcte d'une interaction sont développées dans la partie 05 du corpus.

### Les diagrammes causaux acycliques (DAG)

Les diagrammes causaux acycliques (*directed acyclic graphs*, DAG) sont des outils graphiques permettant de représenter explicitement les hypothèses causales reliant exposition, outcome, facteurs de confusion et médiateurs, avant de décider quelles variables ajuster dans une analyse. Bien que peu d'articles publiés présentent explicitement leur DAG, un lecteur critique peut en construire un mentalement pour vérifier la cohérence du plan d'ajustement statistique décrit dans les Methods.

## Exemple biomédical

Une étude de cohorte examine l'association entre consommation de tabac et incidence du cancer du poumon, en ajustant pour l'âge, le sexe et le niveau socio-économique, considérés comme facteurs de confusion plausibles influençant à la fois l'exposition tabagique et le risque de cancer indépendamment du tabac lui-même. L'étude n'ajuste en revanche pas pour la présence de lésions pulmonaires précancéreuses détectées en cours de suivi, correctement traitées comme un médiateur ou un marqueur intermédiaire sur le chemin causal entre tabac et cancer, et non comme un facteur de confusion à neutraliser.

## Comment le reconnaître dans un article

La liste des variables d'ajustement se trouve généralement dans la sous-section statistique des Methods, sous une formulation telle que « models were adjusted for age, sex, and body mass index ». Vérifier, pour chaque variable listée, si elle est plausiblement antérieure à l'exposition (facteur de confusion probable) ou plausiblement postérieure à l'exposition et intermédiaire vers l'outcome (médiateur probable, à ne pas ajuster si l'effet total est recherché).

## Comment détecter les erreurs associées

Le signal d'alerte principal est l'ajustement pour une variable qui constitue manifestement un médiateur plutôt qu'un facteur de confusion, ce qui atténue artificiellement l'effet estimé de l'exposition étudiée, un phénomène parfois appelé sur-ajustement par contrôle d'un médiateur (*overadjustment*). Un autre signal est l'absence d'ajustement pour un facteur de confusion connu et plausible dans le domaine étudié, qui laisse subsister un biais de confusion résiduel.

## Application pratique

Pour chaque variable d'ajustement listée dans les Methods d'un article, classez-la mentalement comme facteur de confusion probable, médiateur probable, ou modificateur d'effet potentiel, et évaluez si ce classement est cohérent avec la stratégie d'analyse employée par les auteurs.

## Erreurs fréquentes

Traiter toute covariable statistiquement associée à l'exposition et à l'outcome comme un facteur de confusion à ajuster automatiquement, sans considérer sa position causale probable, ce qui conduit à ajuster à tort pour des médiateurs et à biaiser l'estimation de l'effet total recherché.

## Méthode du chercheur expérimenté

Un chercheur expérimenté construit, au moins mentalement, un diagramme causal simplifié avant de juger la stratégie d'ajustement d'une étude, en se demandant pour chaque variable d'ajustement si elle précède ou suit plausiblement l'exposition dans la chaîne causale supposée.

## Checklist

- [ ] Les variables d'ajustement sont-elles justifiées comme facteurs de confusion plausibles, antérieurs à l'exposition ?
- [ ] Une variable ajustée pourrait-elle en réalité être un médiateur, situé sur le chemin causal entre exposition et outcome ?
- [ ] Un facteur de confusion connu et plausible dans le domaine étudié a-t-il été omis de l'ajustement ?
- [ ] Une interaction ou modification d'effet pertinente a-t-elle été explorée ?

## Ce qu'il faut retenir

La distinction entre facteur de confusion, médiateur et modificateur d'effet repose sur la position causale supposée de la variable, non sur sa seule association statistique. Ajuster à tort pour un médiateur biaise l'estimation de l'effet total que l'étude cherche à mesurer.

## Questions d'auto-évaluation

1. Quel critère permet de distinguer un facteur de confusion d'un médiateur ?
2. Pourquoi ajuster pour un médiateur biaise-t-il l'estimation de l'effet total d'une exposition ?
3. En quoi un modificateur d'effet diffère-t-il fondamentalement d'un facteur de confusion ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`. Les diagrammes causaux acycliques sont un outil largement documenté en épidémiologie méthodologique moderne.
