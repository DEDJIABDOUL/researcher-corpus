# Projet final : correction commentée

## Objectif de ce chapitre

Ce chapitre propose une analyse critique complète et commentée de l'article fictif présenté dans le chapitre précédent, en mobilisant explicitement les compétences développées dans l'ensemble du corpus. Comparez cette correction à votre propre analyse, en identifiant les problèmes que vous aviez repérés et ceux qui vous auraient échappé.

## Question scientifique et hypothèse (partie 03)

La question scientifique est raisonnablement claire : identifier une signature d'expression génique circulante prédictive de la réponse à l'anti-PD-1 dans le mélanome métastatique. Cependant, l'hypothèse n'est jamais formulée explicitement dans l'introduction : aucune signature ni aucun gène candidat n'est annoncé a priori, ce qui constitue un premier signal d'alerte quant à la nature possiblement exploratoire, plutôt que confirmatoire, de l'analyse réalisée.

## Design et population (partie 03)

Le design n'est pas explicitement nommé, mais correspond à une étude de cohorte prospective monocentrique de très petite taille. La taille d'échantillon, 22 patients, est extrêmement limitée au regard de l'objectif poursuivi : construire et évaluer un modèle prédictif à partir de l'expression de gènes issus d'un panel de 400 gènes. Ce déséquilibre entre le nombre de variables potentielles (400 gènes) et le nombre de sujets (22) constitue une situation de grande dimension sévère, développée dans la partie 03 et la partie 07 du corpus, propice au surajustement.

## Statistiques et comparaisons multiples (partie 04)

Le texte mentionne que 15 gènes ont été identifiés comme significativement associés à la réponse, chacun avec p<0,05, à partir d'un panel de 400 gènes testés, sans aucune mention d'une correction pour comparaisons multiples. En appliquant le raisonnement développé dans la partie 04 du corpus, on attendrait environ 20 faux positifs par hasard seul (400 × 0,05) si aucune association réelle n'existait, un nombre du même ordre de grandeur que les 15 gènes rapportés comme significatifs. Ce simple calcul révèle que les résultats rapportés ne peuvent pas être distingués de façon fiable d'un résultat obtenu entièrement par hasard, en l'absence de toute correction.

## Surajustement et absence de validation externe (partie 05, partie 07)

Le texte des Methods précise explicitement que « a predictive model was built and evaluated using the same cohort », c'est-à-dire que la performance du modèle (AUC de 0,94) a été mesurée sur les mêmes données ayant servi à sélectionner les 15 gènes et à construire le modèle. Il s'agit d'un cas d'école de surajustement et de fuite de données, développé dans la partie 05 et la partie 07 du corpus : une performance mesurée dans ces conditions est presque garantie d'être artificiellement optimiste, et ne renseigne en rien sur la performance réelle attendue sur de nouvelles données indépendantes. Aucune validation externe, sur une cohorte indépendante, n'est mentionnée.

## Figures (partie 06)

La heatmap du Figure 1, décrite comme séparant clairement les répondeurs des non-répondeurs, doit être interprétée avec prudence : dans la mesure où les 15 gènes affichés ont été spécifiquement sélectionnés parce qu'ils différencient statistiquement les deux groupes dans ce même échantillon, il est presque mathématiquement garanti que la heatmap montrera une séparation visuelle nette, cette séparation ne constituant en rien une preuve indépendante de la validité de la signature.

## Interprétation et registre de prudence (partie 02)

La discussion emploie un registre affirmatif (« demonstrate », « strongly predicts », « powerful ») disproportionné par rapport à un design de cohorte unique, non validée, de très petite taille et sans correction pour comparaisons multiples. Selon l'échelle de prudence développée dans la partie 02 du corpus, un registre de niveau 5-6 (« these findings suggest a possible association, which requires validation ») aurait été plus approprié qu'un registre de niveau 9-10.

## Mécanisme biologique proposé (partie 05, partie 09)

La discussion propose un mécanisme biologique (« this signature captures the pre-existing immune activation state ») présenté comme un fait établi plutôt que comme une hypothèse plausible mais non directement testée par l'étude, un excès d'affirmation développé dans la partie 09 du corpus.

## Limites reconnues et non reconnues (partie 09, partie 11)

La discussion ne reconnaît aucune limite substantielle, se contentant d'annoncer des études futures dans de plus larges cohortes sans jamais mentionner explicitement la petite taille de l'échantillon actuel, l'absence de validation externe, ni l'absence de correction pour comparaisons multiples, trois limites pourtant majeures au regard des critères développés dans ce corpus.

## Conclusion excessive (partie 08, partie 09)

La conclusion affirme un « potentiel immédiat d'application clinique », une affirmation en flagrante disproportion avec le niveau de preuve disponible : un signal statistique non corrigé, mesuré sur un échantillon de 22 patients, évalué sur les mêmes données ayant servi à sa construction, sans validation externe. En appliquant la grille en cinq questions développée dans la partie 08 du corpus : les données répondent partiellement à la question posée (question 1, partiellement validée), la méthode ne permet pas réellement de tester la validité prédictive de la signature en raison de l'absence de séparation entraînement-test (question 2, invalidée), les résultats ne soutiennent pas l'affirmation compte tenu du problème de comparaisons multiples et de surajustement (question 3, invalidée), l'affirmation dépasse très largement les données (question 4, fortement invalidée), et la généralisation à une application clinique immédiate n'est absolument pas légitime à ce stade (question 5, invalidée).

## Reproductibilité (partie 08)

Aucune mention de la disponibilité des données ou du code, aucune mention des logiciels et versions employés pour l'analyse d'expression différentielle, aucun protocole pré-enregistré mentionné.

## Rédaction et écart abstract-corps (partie 02, partie 09)

L'abstract reproduit le même registre affirmatif excessif que la discussion (« demonstrates strong potential », « readily implemented »), sans aucune mention des limites méthodologiques majeures identifiées ci-dessus, ce qui constitue un signal de spin développé dans la partie 09 du corpus, particulièrement problématique dans l'élément de l'article le plus susceptible d'être lu isolément.

## Synthèse : ce qu'un chercheur expérimenté conclurait

Un chercheur expérimenté, appliquant l'ensemble des compétences développées dans ce corpus, conclurait que cet article présente un signal exploratoire préliminaire potentiellement intéressant, mais totalement insuffisant pour justifier les affirmations formulées dans l'abstract et la conclusion. Les problèmes identifiés, en particulier l'absence de correction pour comparaisons multiples, le surajustement lié à l'évaluation du modèle sur les données d'entraînement elles-mêmes, et l'absence de validation externe, sont suffisamment sévères pour remettre en question la fiabilité même de la signature de 15 gènes rapportée, indépendamment de sa performance apparemment impressionnante (AUC de 0,94). Une conclusion proportionnée se limiterait à présenter ces résultats comme une observation exploratoire préliminaire, justifiant une étude de validation dans une cohorte indépendante avec une séparation stricte entre données d'entraînement et de test, avant toute évocation d'une application clinique.

## Ce qu'il faut retenir de ce projet final

Cet exercice illustre comment un ensemble limité mais caractéristique de faiblesses méthodologiques et statistiques, chacune développée séparément dans une partie distincte de ce corpus, peut se combiner dans un article unique pour produire une conclusion en apparence impressionnante mais scientifiquement peu fiable. La compétence développée tout au long de ce corpus consiste précisément à savoir identifier systématiquement ces faiblesses, indépendamment de la sophistication apparente ou de l'attractivité du résultat rapporté.
