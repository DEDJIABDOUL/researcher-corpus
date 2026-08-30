# Forest plots, courbes de Kaplan-Meier et courbes ROC

## Objectifs d'apprentissage

Savoir lire de façon critique les trois figures les plus caractéristiques de la recherche clinique et épidémiologique, en mobilisant les concepts statistiques développés dans la partie 04 du corpus.

## Pourquoi ce concept est important

Ces trois figures condensent une quantité d'information considérable et sont omniprésentes dans les méta-analyses, les études pronostiques et les études diagnostiques. Une lecture rapide mais rigoureuse de ces figures permet souvent, à elle seule, de se former une opinion fiable du résultat principal d'un article avant même de lire le texte narratif associé, conformément à la méthode de lecture en plusieurs passes développée dans la partie 01 du corpus.

## Comprendre intuitivement

Un forest plot juxtapose les résultats de plusieurs études pour permettre une comparaison visuelle directe de leur cohérence. Une courbe de Kaplan-Meier montre l'évolution dans le temps d'une probabilité de survie sans événement. Une courbe ROC montre le compromis entre deux types d'erreurs possibles d'un test diagnostique selon le seuil de décision choisi.

## Définition scientifique

Ces trois figures ont été introduites conceptuellement dans les chapitres précédents du corpus : le forest plot dans la partie 03 à propos des méta-analyses, la courbe de Kaplan-Meier et le hazard ratio dans la partie 04 à propos de l'analyse de survie, et la courbe ROC dans la partie 04 à propos des tests diagnostiques. Ce chapitre se concentre sur leur lecture visuelle pratique.

## Explication approfondie

### Lecture d'un forest plot

Un forest plot présente, pour chaque étude incluse dans une méta-analyse, un carré représentant l'estimation ponctuelle d'effet, dont la taille est souvent proportionnelle au poids accordé à cette étude dans l'estimation combinée, généralement lié à sa taille d'échantillon ou à sa précision. Une ligne horizontale traversant chaque carré représente l'intervalle de confiance de cette étude individuelle. Une ligne verticale, généralement positionnée à la valeur nulle (1 pour un odds ratio ou un hazard ratio, 0 pour une différence de moyennes), permet d'apprécier immédiatement si chaque étude individuelle atteint la significativité statistique : un intervalle de confiance ne croisant pas cette ligne verticale correspond à un résultat significatif pour cette étude. En bas du graphique, un losange représente l'estimation combinée de la méta-analyse et son intervalle de confiance, généralement plus étroit que celui de chaque étude individuelle, reflétant le gain de précision apporté par la combinaison des données.

L'ordre de lecture recommandé d'un forest plot est le suivant : d'abord évaluer la cohérence visuelle générale des estimations ponctuelles à travers les études, en notant si elles se situent globalement du même côté de la ligne nulle malgré une possible variabilité d'ampleur ; ensuite évaluer la variabilité des tailles des carrés, reflétant le poids inégal des études ; enfin regarder le losange final et son intervalle de confiance. Une forte dispersion visuelle des carrés individuels, largement au-delà de ce qu'expliquerait leur simple imprécision statistique respective, est un signal visuel direct d'hétérogénéité, concept développé dans la partie 03 du corpus.

### Lecture d'une courbe de Kaplan-Meier

Comme développé dans la partie 04 du corpus, une courbe de Kaplan-Meier présente en ordonnée la probabilité cumulée de survie sans événement et en abscisse le temps de suivi. L'ordre de lecture recommandé est le suivant : d'abord observer si les courbes comparées se croisent à un moment quelconque du suivi, ce qui questionnerait l'hypothèse des risques proportionnels sous-jacente à un hazard ratio global unique ; ensuite observer l'écart vertical entre les courbes à différents moments du suivi, qui renseigne sur l'ampleur clinique de la différence à ces moments précis ; enfin vérifier la présence des marques de censure et le nombre de sujets à risque à différents temps, souvent rapporté sous la courbe elle-même (*numbers at risk table*), qui informe sur la fiabilité de la portion de courbe considérée, la précision de l'estimation se dégradant généralement vers la fin du suivi lorsque peu de sujets restent à risque.

### Lecture d'une courbe ROC

Comme développé dans la partie 04 du corpus, une courbe ROC présente la sensibilité en fonction de 1 moins la spécificité pour l'ensemble des seuils possibles d'un test ou d'un modèle. L'ordre de lecture recommandé est le suivant : d'abord évaluer visuellement l'éloignement de la courbe par rapport à la diagonale, indiquant la performance discriminante globale ; ensuite localiser, si elle est indiquée, la position du seuil de décision cliniquement retenu par les auteurs sur la courbe, permettant d'apprécier le compromis sensibilité-spécificité effectivement choisi pour l'usage clinique proposé ; enfin comparer, lorsque plusieurs courbes ROC de modèles différents sont superposées sur un même graphique, leur position relative pour juger visuellement de la supériorité discriminante de l'un par rapport à l'autre.

## Exemple biomédical

Un forest plot d'une méta-analyse sur l'efficacité d'un traitement anticoagulant montre douze études dont les carrés sont tous situés du même côté de la ligne nulle, avec des tailles de carrés variables reflétant des tailles d'échantillon différentes, et un losange final nettement à gauche de la ligne nulle avec un intervalle de confiance étroit. Cette configuration visuelle suggère une cohérence forte entre études et un résultat combiné précis. À l'inverse, un forest plot où les carrés individuels sont dispersés de part et d'autre de la ligne nulle, certains significativement en faveur du traitement, d'autres significativement en sa défaveur, signale une hétérogénéité importante qui devrait inciter à rechercher activement, dans le texte de la méta-analyse, une exploration des sources possibles de cette hétérogénéité avant d'accepter le losange final comme un résumé fiable et actionnable.

## Comment le reconnaître dans un article

Le forest plot figure typiquement dans les résultats des méta-analyses et parfois dans les analyses en sous-groupes des essais cliniques. La courbe de Kaplan-Meier figure dans les études de survie, en particulier en oncologie. La courbe ROC figure dans les études évaluant un test diagnostique ou un modèle prédictif.

## Comment détecter les erreurs associées

Pour un forest plot, un signal d'alerte est une forte dispersion visuelle des carrés non discutée dans le texte. Pour une courbe de Kaplan-Meier, un signal est un croisement des courbes non mentionné. Pour une courbe ROC, un signal est l'absence d'indication de l'ensemble de données utilisé (entraînement ou validation externe) pour sa construction.

## Application pratique

Pour chacune de ces trois figures, appliquez systématiquement l'ordre de lecture recommandé décrit dans ce chapitre avant de lire le texte narratif qui les accompagne, afin de vous former une première impression indépendante du résultat.

## Erreurs fréquentes

Se concentrer uniquement sur le résultat combiné final (le losange d'un forest plot, le hazard ratio global d'une courbe de survie, l'AUC d'une courbe ROC) sans examiner la cohérence ou la forme visuelle de l'ensemble de la figure qui le sous-tend.

## Méthode du chercheur expérimenté

Un chercheur expérimenté passe systématiquement plus de temps à examiner la forme complète de ces figures qu'à lire le chiffre résumé qui les accompagne dans le texte, car cette forme contient une information sur l'hétérogénéité, la cohérence temporelle ou la performance à différents seuils que le seul chiffre résumé ne peut transmettre.

## Checklist

- [ ] Pour un forest plot, la dispersion visuelle des estimations individuelles a-t-elle été évaluée avant de considérer le résultat combiné ?
- [ ] Pour une courbe de Kaplan-Meier, les courbes comparées se croisent-elles, et le nombre de sujets à risque à chaque temps est-il indiqué ?
- [ ] Pour une courbe ROC, l'ensemble de données utilisé pour sa construction (entraînement ou validation) est-il précisé ?
- [ ] Le seuil de décision cliniquement retenu est-il positionné sur la courbe ROC, le cas échéant ?

## Ce qu'il faut retenir

Ces trois figures contiennent une information visuelle bien plus riche que le seul chiffre résumé qui les accompagne généralement dans le texte. Une lecture attentive de leur forme complète, avant la lecture du texte narratif, permet de se former une opinion indépendante et souvent plus nuancée du résultat.

## Questions d'auto-évaluation

1. Que signale une forte dispersion visuelle des carrés individuels dans un forest plot, au-delà de leur seule position moyenne ?
2. Pourquoi le nombre de sujets à risque à différents temps est-il une information importante pour interpréter la fiabilité d'une courbe de Kaplan-Meier ?
3. Pourquoi est-il important de savoir si une courbe ROC a été construite sur les données d'entraînement ou sur un ensemble de validation externe ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
