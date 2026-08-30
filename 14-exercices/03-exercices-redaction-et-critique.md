# Exercices : rédaction et critique

## Objectif de ce chapitre

Ces exercices couvrent les compétences développées dans les parties 07, 08, 09, 10 et 11 du corpus : génomique et bioinformatique, reproductibilité, rédaction scientifique, formulations et évaluation par les pairs. Tous les extraits utilisés sont fictifs et construits à des fins strictement pédagogiques.

## Exercice 1 : réécrire une phrase scientifiquement incorrecte

Réécrivez chacune des phrases suivantes, tirées d'articles fictifs, pour corriger le problème de rigueur scientifique identifié, en vous appuyant sur les parties 02, 08 et 09 du corpus.

a) « This observational study proves that regular consumption of compound Y prevents cardiovascular disease. »

b) « The p value of 0.06 shows a strong trend toward significance, indicating that the treatment is likely effective. »

c) « Our machine learning model achieved 98% accuracy, demonstrating that it is ready for clinical deployment. » (précisez le contexte manquant nécessaire pour juger cette affirmation)

## Exercice 2 : critiquer un extrait de Results fictif

Identifiez le problème de rédaction dans l'extrait suivant, tiré d'un article fictif, et proposez une reformulation appropriée.

« The novel therapy showed a remarkably powerful effect on tumor shrinkage, clearly outperforming standard treatment and offering new hope for patients (mean tumor shrinkage 12% vs. 9%, p=0.04). »

## Exercice 3 : identifier les éléments manquants pour la reproductibilité

Lisez l'extrait suivant, tiré des Methods d'un article bioinformatique fictif, et listez au moins quatre éléments manquants nécessaires à sa reproductibilité computationnelle, selon les critères développés dans la partie 07 du corpus.

« RNA-seq reads were aligned to the reference genome and gene expression was quantified. Differential expression analysis was performed to identify genes associated with treatment response. »

## Exercice 4 : proposer une analyse statistique appropriée

Un chercheur dispose de données transcriptomiques (20000 gènes) sur 15 échantillons tumoraux répondeurs et 12 échantillons non répondeurs à un traitement, provenant tous d'un seul centre, et souhaite identifier des gènes différentiellement exprimés associés à la réponse. Proposez, en vous appuyant sur les parties 03, 04 et 07 du corpus, un plan d'analyse comportant au minimum : une considération sur la taille de l'échantillon, une méthode statistique appropriée, une gestion du problème des comparaisons multiples, et une réserve méthodologique importante à mentionner explicitement dans les limites de l'étude.

## Exercice 5 : évaluer une conclusion avec la grille en cinq questions

Un article observationnel rétrospectif rapporte une association entre la consommation d'un complément alimentaire et une réduction du risque de déclin cognitif chez des personnes âgées, ajustée pour l'âge, le sexe et le niveau d'éducation. La conclusion de l'article recommande la prise systématique de ce complément chez toutes les personnes de plus de soixante-cinq ans pour prévenir le déclin cognitif.

Appliquez la grille en cinq questions développée dans la partie 08 du corpus pour évaluer la validité de cette conclusion, et rédigez une conclusion alternative plus proportionnée aux données décrites.

## Exercice 6 : jouer le rôle du reviewer

En vous appuyant sur la grille développée dans la partie 11 du corpus, rédigez trois commentaires majeurs et deux commentaires mineurs pour l'étude décrite dans l'exercice 4, en tant que reviewer évaluant ce manuscrit pour publication.

## Corrigé indicatif

**Exercice 1.** a) Reformulation appropriée : « This observational study found that regular consumption of compound Y was associated with a lower incidence of cardiovascular disease. Given the observational design, causality cannot be established, and residual confounding cannot be excluded. » b) Reformulation appropriée : « The difference did not reach the conventional threshold of statistical significance (p=0.06). This result does not allow conclusions regarding treatment efficacy without further investigation, particularly given the possibility of limited statistical power. » c) Contexte manquant nécessaire : sur quel ensemble de données cette accuracy de 98 % a-t-elle été mesurée (entraînement ou validation externe indépendante) ; quelle est la taille de l'échantillon utilisé pour cette évaluation ; une validation sur une cohorte externe indépendante a-t-elle été réalisée avant d'envisager un déploiement clinique, conformément à la partie 07 du corpus.

**Exercice 2.** Le problème est le mélange entre présentation factuelle et interprétation évaluative dans la section Results, avec un vocabulaire orienté (« remarkably powerful », « clearly outperforming », « new hope ») inapproprié à cette section, selon la partie 09 du corpus. Reformulation appropriée : « Tumor shrinkage was greater with the novel therapy than with standard treatment (mean 12% vs. 9%, p=0.04). » L'interprétation de l'ampleur clinique de cette différence et toute évocation d'espoir thérapeutique relèvent de la Discussion, avec un registre approprié à la significativité modeste (p=0,04) et à l'ampleur de la différence observée.

**Exercice 3.** Éléments manquants : le logiciel et la version employés pour l'alignement des lectures ; le logiciel et la version employés pour la quantification de l'expression génique ; la méthode de normalisation employée avant l'analyse d'expression différentielle ; le modèle statistique et la méthode de correction pour comparaisons multiples employés pour l'analyse d'expression différentielle ; l'absence de mention de la disponibilité du code et des données.

**Exercice 4.** Éléments attendus dans la réponse : la taille d'échantillon (27 échantillons pour 20000 gènes testés) constitue une situation de grande dimension sévère nécessitant une prudence particulière ; une méthode statistique adaptée aux données de comptage RNA-seq avec correction pour comparaisons multiples, idéalement un contrôle du taux de fausses découvertes plutôt qu'une correction de Bonferroni compte tenu du grand nombre de tests ; une réserve méthodologique importante concernant l'absence de validation externe sur une cohorte indépendante avant toute interprétation clinique des gènes identifiés, ainsi que l'origine monocentrique de l'échantillon limitant sa représentativité.

**Exercice 5.** Application de la grille : première question, les données (association ajustée) répondent à une question d'association, mais pas à une question d'efficacité préventive causale ; deuxième question, le design observationnel rétrospectif ne permet pas de tester un effet causal ; troisième question, l'ampleur et la précision de l'association devraient être examinées avant d'accepter la conclusion ; quatrième question, l'affirmation d'une recommandation de prise systématique dépasse largement ce qu'une association observationnelle ajustée permet d'établir, en particulier en l'absence d'essai contrôlé randomisé testant directement l'effet de la supplémentation ; cinquième question, la généralisation à « toutes les personnes de plus de soixante-cinq ans » doit être vérifiée par rapport à la population effectivement représentée dans l'échantillon étudié. Conclusion alternative proportionnée : « Cette étude observationnelle rétrospective a identifié une association entre la consommation de ce complément alimentaire et une réduction du risque de déclin cognitif, indépendante de l'âge, du sexe et du niveau d'éducation. Ces résultats justifient la conduite d'un essai contrôlé randomisé pour évaluer un éventuel effet préventif causal avant toute recommandation de supplémentation systématique. »

**Exercice 6.** Exemples de commentaires majeurs possibles : l'absence de validation externe pour les gènes différentiellement exprimés identifiés, essentielle avant toute interprétation clinique (partie 07) ; la taille d'échantillon très limitée par rapport au nombre de gènes testés, appelant une discussion approfondie du risque de surajustement (partie 05) ; l'origine monocentrique de la cohorte, limitant la généralisabilité des résultats (partie 03). Exemples de commentaires mineurs possibles : préciser les versions des logiciels bioinformatiques employés (partie 07) ; clarifier la définition opérationnelle exacte du critère de réponse au traitement utilisé pour classer les échantillons (partie 03).
