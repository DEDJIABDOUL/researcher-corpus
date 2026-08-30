# Rédiger les Methods

## Objectifs d'apprentissage

Savoir rédiger une section Methods suffisamment détaillée pour permettre la reproductibilité de l'étude, en couvrant systématiquement tous les éléments nécessaires à son évaluation critique par un lecteur.

## Pourquoi ce concept est important

La section Methods est, comme établi dans la partie 01 du corpus, la section la plus dense en information méthodologique et la plus déterminante pour la validité perçue d'une étude. Sa rédaction doit satisfaire un critère précis, plus exigeant qu'il n'y paraît : un chercheur compétent du domaine, disposant uniquement de cette section, devrait pouvoir reproduire l'étude de façon suffisamment fidèle.

## Comprendre intuitivement

Rédiger des Methods ne consiste pas à raconter ce qui a été fait, mais à documenter précisément comment cela a été fait, avec un niveau de détail permettant une réplication indépendante. Chaque choix méthodologique important, y compris ceux qui semblent évidents à l'auteur, doit être explicité pour un lecteur qui ne partage pas nécessairement le même contexte implicite.

## Définition scientifique

La section Methods (*Methods*, parfois *Materials and Methods*) décrit la population ou les échantillons étudiés, le design de l'étude, les procédures expérimentales ou cliniques, les variables mesurées, et les méthodes d'analyse statistique employées, avec un niveau de détail permettant l'évaluation critique et la reproductibilité de l'étude.

## Explication approfondie

### Population et échantillonnage

Décrire précisément la source de la population étudiée, les critères d'inclusion et d'exclusion, tels que développés dans la partie 03 du corpus, et la période de recrutement. Pour une étude expérimentale sur du matériel biologique, préciser l'origine des échantillons, leur préparation et leur conservation.

### Design de l'étude

Nommer explicitement le design employé, selon la terminologie développée dans la partie 03 du corpus (essai contrôlé randomisé, cohorte prospective ou rétrospective, cas-témoins, transversale), plutôt que de le laisser implicite ou déductible seulement à partir d'une lecture attentive.

### Variables et définitions opérationnelles

Définir précisément chaque variable mesurée, en particulier l'exposition, l'outcome, et les covariables d'ajustement, développées dans la partie 03 du corpus. Une définition opérationnelle précise indique exactement comment une variable a été mesurée ou catégorisée, par exemple les seuils exacts utilisés pour définir une variable binaire à partir d'une mesure continue.

### Procédures et protocoles

Décrire les procédures expérimentales, cliniques ou de mesure avec suffisamment de détail pour permettre leur reproduction, en citant les protocoles standardisés existants lorsqu'ils sont employés, plutôt que de les redécrire intégralement, et en précisant explicitement toute déviation par rapport à un protocole standard cité.

### Méthodes statistiques

La sous-section statistique des Methods, souvent la plus scrutée par un lecteur critique compte tenu de l'ensemble des considérations développées dans la partie 04 du corpus, doit préciser : les tests et modèles statistiques employés pour chaque analyse, les variables d'ajustement incluses dans les modèles multivariés et leur justification, le traitement des données manquantes, la méthode de correction pour comparaisons multiples le cas échéant, le calcul de taille d'échantillon a priori pour les essais cliniques, et le logiciel statistique employé avec sa version.

### Contrôle qualité

Pour les études omiques et computationnelles, développées dans la partie 07 du corpus, décrire les étapes de contrôle qualité appliquées aux données, les critères d'exclusion d'échantillons de mauvaise qualité, et les méthodes de normalisation employées.

### Considérations éthiques

Mentionner l'approbation par un comité d'éthique compétent, le recueil du consentement éclairé des participants le cas échéant, et la conformité aux réglementations applicables en matière de protection des données, particulièrement pertinente pour les études impliquant des données génomiques ou cliniques sensibles.

### Gestion des données et disponibilité

Indiquer, comme développé dans la partie 08 du corpus, la disponibilité des données et du code utilisés pour l'analyse, ainsi que toute référence à un protocole pré-enregistré ou un numéro d'enregistrement d'essai clinique.

### Le test de reproductibilité comme critère de relecture

Avant de finaliser une section Methods, un exercice de relecture utile consiste à se demander, pour chaque étape décrite, si un collègue compétent du domaine, ne disposant que de ce texte, pourrait reproduire cette étape sans avoir à deviner ou à supposer une information non explicitée.

## Exemple biomédical

Une phrase de Methods insuffisamment précise pourrait se lire : « Blood samples were collected and analyzed for the biomarker. » Une version révisée, satisfaisant le critère de reproductibilité, préciserait : « Venous blood samples were collected in EDTA tubes at baseline, prior to treatment initiation, and centrifuged within two hours at 4°C. Plasma concentrations of the biomarker were measured using a commercially available ELISA kit (manufacturer, catalog number), according to the manufacturer's instructions, with samples analyzed in duplicate and a coefficient of variation below 10% required for inclusion. » Cette seconde version précise le moment de prélèvement (pertinent pour l'interprétation clinique), la méthode exacte de mesure, et un critère de qualité appliqué aux mesures, des éléments absents de la première version mais nécessaires à une évaluation critique complète et à une éventuelle reproduction.

## Comment le reconnaître dans un article

Une section Methods bien rédigée est généralement organisée en sous-sections clairement identifiées (population, design, variables, procédures, analyse statistique), facilitant la localisation rapide de chaque type d'information par le lecteur.

## Comment détecter les erreurs associées

Un signal d'alerte est l'emploi de formulations vagues (« standard procedures were followed », « appropriate statistical tests were used ») sans précision suffisante pour évaluer si ces procédures et tests étaient effectivement appropriés au contexte spécifique de l'étude.

## Application pratique

Relisez systématiquement votre propre section Methods en vous demandant, pour chaque phrase, si un lecteur extérieur au projet pourrait reproduire l'étape décrite sans information supplémentaire non fournie dans le texte.

## Erreurs fréquentes

Décrire ce qui a été fait de façon narrative sans préciser les paramètres exacts permettant une reproduction, par exemple mentionner l'usage d'un test statistique sans préciser les variables exactes incluses dans un modèle multivarié ou les critères exacts de définition d'une variable.

## Méthode du chercheur expérimenté

Un chercheur expérimenté rédige sa section Methods en pensant systématiquement aux questions qu'un reviewer rigoureux, selon la grille développée dans la partie 11 du corpus, poserait pour chaque choix méthodologique, et anticipe ces questions en fournissant directement l'information nécessaire dans le texte.

## Checklist

- [ ] La population, les critères d'inclusion et d'exclusion sont-ils précisément décrits ?
- [ ] Le design de l'étude est-il explicitement nommé ?
- [ ] Chaque variable importante est-elle définie de façon opérationnelle précise ?
- [ ] La méthode statistique, les variables d'ajustement et le traitement des données manquantes sont-ils explicités ?
- [ ] La disponibilité des données et du code est-elle mentionnée ?

## Ce qu'il faut retenir

Une section Methods rigoureuse satisfait un critère de reproductibilité explicite : un lecteur compétent du domaine devrait pouvoir reproduire l'étude à partir de cette seule section, sans avoir à deviner une information non explicitée.

## Questions d'auto-évaluation

1. Pourquoi une formulation telle que « standard procedures were followed » constitue-t-elle une faiblesse de rédaction, même lorsque les procédures employées sont effectivement standard ?
2. Quels éléments une définition opérationnelle précise d'une variable doit-elle inclure ?
3. Pourquoi la disponibilité des données et du code doit-elle être mentionnée explicitement dans les Methods ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`, notamment les guidelines CONSORT, STROBE et les recommandations de l'ICMJE pour le niveau de détail attendu dans les Methods.
