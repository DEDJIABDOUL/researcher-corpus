# Exercices : biostatistiques et biais

## Objectif de ce chapitre

Ces exercices couvrent les compétences développées dans les parties 04, 05 et 06 du corpus : biostatistiques, biais et erreurs, et analyse des figures. Tous les scénarios et extraits utilisés sont fictifs et construits à des fins strictement pédagogiques.

## Exercice 1 : interpréter un résultat statistique

Un article rapporte : « Treatment with drug X was associated with a mean reduction in tumor size of 2.1 mm compared with placebo (95% CI: 0.3-3.9 mm, p=0.02) in a trial of 5000 patients. »

a) Ce résultat est-il statistiquement significatif ? Justifiez à partir de deux éléments distincts du texte.

b) Discutez la pertinence clinique probable de ce résultat, indépendamment de sa significativité statistique.

c) Quel élément de la taille de l'échantillon devrait attirer votre attention dans l'interprétation de la force de cette significativité ?

## Exercice 2 : puissance et absence de signification

Un article de petite taille (n=40) rapporte : « No significant difference in response rate was observed between the two treatment arms (45% vs. 38%, p=0.52). The authors conclude that the two treatments are equally effective. »

Critiquez cette conclusion en vous appuyant sur les concepts développés dans la partie 04 du corpus.

## Exercice 3 : choisir un test statistique

Pour chacun des scénarios suivants, indiquez quel test statistique, parmi ceux développés dans la partie 04 du corpus, serait le plus approprié, et justifiez votre choix.

a) Comparer l'âge moyen (variable continue, distribution approximativement normale) entre deux groupes indépendants de patients, chacun composé de plus de 100 sujets.

b) Comparer la durée de séjour hospitalier (variable continue, fortement asymétrique, avec quelques valeurs extrêmes) entre deux groupes de 15 patients chacun.

c) Comparer la proportion de patients présentant une complication postopératoire (variable binaire) entre deux groupes, avec un effectif attendu de 3 patients dans une cellule du tableau de contingence.

d) Évaluer l'association entre une exposition binaire et un délai jusqu'à un événement, en tenant compte de données censurées.

## Exercice 4 : comparaisons multiples

Une étude transcriptomique teste l'association entre l'expression de 18000 gènes et la réponse à un traitement, sans mentionner de méthode de correction pour comparaisons multiples, et rapporte 40 gènes avec une valeur p inférieure à 0,05 comme des découvertes significatives.

a) Estimez approximativement le nombre de faux positifs attendus par hasard seul si aucune association réelle n'existait.

b) Que pouvez-vous conclure de cette comparaison quant à la fiabilité des 40 gènes rapportés ?

c) Quelle méthode de correction serait la plus appropriée dans ce contexte, et pourquoi plutôt qu'une autre ?

## Exercice 5 : identifier un biais

Pour chacun des scénarios suivants, identifiez le type de biais le plus plausible parmi ceux développés dans la partie 05 du corpus.

a) Une étude cas-témoins sur l'exposition à un pesticide et une malformation congénitale interroge rétrospectivement les mères sur leur exposition passée ; les mères d'enfants atteints se souviennent et rapportent leur exposition de façon plus détaillée que les mères témoins.

b) Une cohorte de travailleurs exposés à une substance chimique présente une mortalité globale inférieure à celle de la population générale, alors même que la substance est suspectée toxique.

c) Une étude sur un test diagnostique évalue sa sensibilité et sa spécificité uniquement chez des patients présentant des symptômes sévères et typiques de la maladie, alors que le test sera utilisé en pratique chez des patients aux symptômes plus variés et souvent plus discrets.

## Exercice 6 : lecture d'un forest plot décrit textuellement

Une méta-analyse combine huit essais contrôlés randomisés évaluant un traitement anti-inflammatoire dans une maladie auto-immune. Le forest plot décrit textuellement montre : six études avec des carrés situés à gauche de la ligne nulle (en faveur du traitement), dont trois avec un intervalle de confiance ne croisant pas la ligne nulle (significatifs individuellement) ; deux études avec des carrés situés à droite de la ligne nulle, dont une avec un intervalle de confiance ne croisant pas la ligne nulle en défaveur du traitement. Le losange final est situé à gauche de la ligne nulle avec un intervalle de confiance étroit, statistiquement significatif. L'hétérogénéité I² rapportée est de 68 %.

Que devriez-vous rechercher dans le texte de cette méta-analyse avant d'accepter le résultat combiné comme fiable et cliniquement interprétable ?

## Corrigé indicatif

**Exercice 1.** a) Oui, significatif : la valeur p est inférieure à 0,05, et l'intervalle de confiance à 95 % (0,3 à 3,9 mm) exclut la valeur nulle (0). b) Une réduction moyenne de 2,1 mm de la taille tumorale est probablement d'une pertinence clinique limitée en valeur absolue, selon le contexte tumoral précis, indépendamment de sa significativité statistique. c) La taille d'échantillon très importante (5000 patients) explique probablement en grande partie l'obtention de cette significativité malgré un effet de faible ampleur, illustrant la distinction entre significativité statistique et pertinence clinique développée dans la partie 04 du corpus.

**Exercice 2.** La conclusion d'équivalence entre les deux traitements n'est pas justifiée par une simple absence de significativité statistique dans un échantillon de taille modeste (n=40). Cette étude est probablement sous-puissante pour détecter une différence de cette ampleur (7 points de pourcentage) comme statistiquement significative. L'absence de signification ne prouve pas l'absence de différence réelle ; un calcul de puissance a priori, ou a minima une discussion de la puissance de l'étude, serait nécessaire avant d'accepter cette conclusion d'équivalence.

**Exercice 3.** a) t-test de Student, car les données sont continues, approximativement normales, et l'échantillon est suffisamment grand. b) Test de Mann-Whitney, car la distribution est fortement asymétrique et l'échantillon est petit, rendant l'hypothèse de normalité du t-test peu fiable. c) Test exact de Fisher, car l'effectif attendu dans une cellule est inférieur à 5, rendant le test du Chi² inapproprié. d) Régression de Cox, adaptée à l'analyse de données de survie avec censure.

**Exercice 4.** a) Environ 900 faux positifs attendus par hasard seul (18000 × 0,05), un nombre largement supérieur aux 40 gènes rapportés. b) Cette comparaison révèle que les 40 gènes rapportés, en l'absence de toute correction, ne peuvent être distingués de façon fiable d'un résultat obtenu entièrement par hasard, puisque le nombre de faux positifs attendus dépasse largement le nombre de gènes rapportés comme significatifs. c) Un contrôle du taux de fausses découvertes (procédure de Benjamini-Hochberg) serait généralement préféré à une correction de Bonferroni dans ce contexte à très grand nombre de tests, la correction de Bonferroni étant jugée excessivement conservatrice et risquant de manquer des signaux réels.

**Exercice 5.** a) Biais de rappel. b) Biais du travailleur en bonne santé (une forme de biais de sélection). c) Biais de spectre.

**Exercice 6.** Rechercher si les auteurs discutent explicitement les sources possibles de l'hétérogénéité élevée (I²=68 %), par exemple à travers des analyses en sous-groupes ou une méta-régression ; vérifier le choix du modèle statistique employé (à effets fixes ou aléatoires) compte tenu de ce niveau d'hétérogénéité ; et rechercher une évaluation du biais de publication, par exemple à travers un graphique en entonnoir, avant d'accepter le résultat combiné comme une estimation fiable et cliniquement interprétable d'un effet unique et homogène à travers les huit études.
