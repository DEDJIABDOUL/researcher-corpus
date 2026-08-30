# Sensibilité, spécificité, courbe ROC et AUC

## Objectifs d'apprentissage

Comprendre les mesures de performance d'un test diagnostique ou d'un modèle prédictif, savoir interpréter une courbe ROC et son aire sous la courbe, et comprendre l'influence de la prévalence sur les valeurs prédictives.

## Pourquoi ce concept est important

L'évaluation d'un test diagnostique, d'un biomarqueur ou d'un modèle prédictif repose sur un ensemble de mesures dont la signification et la pertinence clinique dépendent fortement du contexte, en particulier de la prévalence de la condition étudiée. Une performance apparemment excellente en termes de sensibilité et de spécificité peut correspondre à une utilité clinique très limitée selon ce contexte.

## Comprendre intuitivement

Un test diagnostique peut se tromper de deux façons différentes : ne pas détecter une condition présente (faux négatif) ou détecter à tort une condition absente (faux positif). Sensibilité et spécificité mesurent respectivement la capacité du test à éviter chacune de ces deux erreurs.

## Définition scientifique

La sensibilité (*sensitivity*) est la proportion de sujets réellement atteints de la condition étudiée correctement identifiés comme positifs par le test. La spécificité (*specificity*) est la proportion de sujets réellement non atteints correctement identifiés comme négatifs par le test.

## Explication approfondie

### Le tableau de contingence à quatre cases

| | Condition présente | Condition absente |
|---|---|---|
| Test positif | Vrai positif (VP) | Faux positif (FP) |
| Test négatif | Faux négatif (FN) | Vrai négatif (VN) |

$$\text{Sensibilité} = \frac{VP}{VP + FN} \qquad \text{Spécificité} = \frac{VN}{VN + FP}$$

### Valeurs prédictives et influence de la prévalence

La valeur prédictive positive (VPP) est la probabilité qu'un sujet testé positif soit réellement atteint de la condition. La valeur prédictive négative (VPN) est la probabilité qu'un sujet testé négatif soit réellement indemne. Contrairement à la sensibilité et à la spécificité, qui sont des propriétés intrinsèques du test, indépendantes de la population testée, les valeurs prédictives dépendent fortement de la prévalence de la condition dans la population testée :

$$VPP = \frac{\text{Sensibilité} \times \text{Prévalence}}{\text{Sensibilité} \times \text{Prévalence} + (1-\text{Spécificité}) \times (1-\text{Prévalence})}$$

Un test présentant une sensibilité et une spécificité de 95 % peut avoir une valeur prédictive positive très faible s'il est appliqué dans une population où la prévalence de la condition étudiée est très basse, car le nombre absolu de faux positifs, même à spécificité élevée, peut dépasser largement le nombre de vrais positifs lorsque les sujets réellement atteints sont rares. C'est un des raisonnements les plus fréquemment mal maîtrisés en lecture critique d'articles sur les tests diagnostiques ou le dépistage.

### La courbe ROC

La courbe ROC (*receiver operating characteristic*) représente, pour toutes les valeurs possibles d'un seuil de décision, la sensibilité (en ordonnée) en fonction de 1 moins la spécificité (en abscisse). Chaque point de la courbe correspond à un seuil différent de classification. Une courbe proche de la diagonale correspond à un test dont la performance n'est pas meilleure que le hasard ; une courbe se rapprochant du coin supérieur gauche correspond à un test combinant sensibilité et spécificité élevées.

### L'aire sous la courbe (AUC)

L'aire sous la courbe ROC (*area under the curve*, AUC) résume en un seul chiffre la performance discriminante d'un test ou d'un modèle sur l'ensemble des seuils possibles, indépendamment du choix d'un seuil de décision particulier. Elle s'interprète comme la probabilité que le test attribue un score plus élevé à un sujet réellement atteint qu'à un sujet réellement indemne, tirés au hasard dans la population. Une AUC de 0,5 correspond à une discrimination équivalente au hasard, une AUC de 1 à une discrimination parfaite. Des repères usuels, à interpréter avec prudence selon le contexte clinique, considèrent une AUC entre 0,7 et 0,8 comme acceptable, entre 0,8 et 0,9 comme bonne, et au-delà de 0,9 comme excellente.

### Ce que l'AUC ne dit pas

L'AUC résume la performance discriminante globale du modèle sur l'ensemble des seuils, mais ne renseigne pas directement sur la performance à un seuil de décision cliniquement pertinent spécifique, ni sur la calibration du modèle, c'est-à-dire l'adéquation entre les probabilités prédites et les fréquences observées. Un modèle peut avoir une excellente AUC tout en étant mal calibré, produisant des probabilités prédites systématiquement trop optimistes ou trop pessimistes. De plus, comme évoqué dans la partie 03 du corpus, une AUC élevée mesurée uniquement sur les données d'entraînement d'un modèle, sans validation externe, ne garantit en rien une performance équivalente sur de nouvelles données.

## Exemple biomédical

Un nouveau test sanguin de dépistage précoce d'un cancer rare, dont la prévalence dans la population générale de dépistage est de 0,1 %, présente une sensibilité de 90 % et une spécificité de 95 %, des performances qui semblent excellentes de prime abord. Le calcul de la valeur prédictive positive révèle cependant que, dans cette population, seulement environ 1,8 % des sujets testés positifs sont réellement atteints du cancer, la grande majorité des résultats positifs étant en réalité des faux positifs, en raison de la très faible prévalence de la condition. Un lecteur critique, en calculant cette valeur prédictive positive, comprend qu'un dépistage en population générale à faible prévalence avec ce test entraînerait une majorité de résultats positifs faussement rassurants ou anxiogènes, malgré une sensibilité et une spécificité individuellement élevées.

## Comment le reconnaître dans un article

Sensibilité, spécificité, valeurs prédictives, courbe ROC et AUC sont généralement rapportées dans les Results des études évaluant un test diagnostique ou un modèle prédictif, souvent accompagnées d'un intervalle de confiance pour l'AUC.

## Comment détecter les erreurs associées

Un signal d'alerte est la mise en avant d'une sensibilité et d'une spécificité élevées sans discussion de la prévalence de la condition dans la population d'application visée, en particulier pour un usage de dépistage en population générale à faible prévalence. Un autre signal est une AUC élevée rapportée uniquement sur les données d'entraînement du modèle, sans validation externe.

## Application pratique

Pour tout test diagnostique évalué dans un article destiné à un usage de dépistage, calculez ou estimez la valeur prédictive positive attendue dans le contexte d'application réel visé, à partir de la prévalence plausible de la condition dans cette population, plutôt que de vous fier uniquement à la sensibilité et à la spécificité rapportées.

## Erreurs fréquentes

Assimiler une sensibilité et une spécificité élevées à une utilité clinique garantie, sans tenir compte de la prévalence de la condition dans la population d'application, ce qui peut conduire à surestimer fortement l'utilité pratique d'un test dans un contexte de dépistage à faible prévalence.

## Méthode du chercheur expérimenté

Un chercheur expérimenté demande systématiquement la prévalence de la condition étudiée dans la population d'application visée avant de juger l'utilité clinique d'un test diagnostique, car cette prévalence détermine directement la valeur prédictive positive, l'information la plus pertinente pour un usage clinique individuel.

## Checklist

- [ ] La sensibilité et la spécificité sont-elles rapportées avec leurs intervalles de confiance ?
- [ ] La valeur prédictive positive est-elle calculée ou calculable pour le contexte d'application visé ?
- [ ] L'AUC est-elle rapportée avec un intervalle de confiance, et sur quel ensemble de données (entraînement ou validation externe) ?
- [ ] La calibration du modèle, au-delà de sa seule capacité discriminante, est-elle discutée ?

## Ce qu'il faut retenir

Sensibilité et spécificité sont des propriétés intrinsèques d'un test, indépendantes de la prévalence, tandis que les valeurs prédictives, les plus pertinentes pour l'interprétation clinique d'un résultat individuel, dépendent fortement de cette prévalence. Une AUC élevée ne garantit ni une bonne calibration ni une généralisabilité au-delà des données d'entraînement.

## Questions d'auto-évaluation

1. Pourquoi un test à sensibilité et spécificité élevées peut-il avoir une valeur prédictive positive faible dans une population à faible prévalence ?
2. Que représente exactement l'aire sous la courbe ROC, en termes de probabilité ?
3. Pourquoi une AUC élevée ne garantit-elle pas la bonne calibration d'un modèle prédictif ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
