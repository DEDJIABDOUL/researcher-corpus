# Planifier l'analyse et préparer la publication

## Objectifs d'apprentissage

Savoir construire un plan d'analyse statistique a priori, savoir organiser la documentation d'un projet de recherche pour en garantir la reproductibilité, et connaître les grandes étapes de préparation d'un manuscrit en vue de sa publication.

## Pourquoi ce concept est important

Ce chapitre synthétise, du point de vue de l'auteur plutôt que du lecteur, l'ensemble des exigences de rigueur méthodologique, statistique et de transparence développées dans les parties précédentes du corpus, en les traduisant en pratiques concrètes à appliquer avant même la collecte des données.

## Comprendre intuitivement

La qualité d'une publication scientifique se construit très en amont de la rédaction elle-même : elle dépend directement de décisions prises avant la collecte des données (choix du design, calcul de taille d'échantillon), pendant l'analyse (respect d'un plan pré-spécifié), et dans la documentation continue du projet (gestion des données, versionnage du code).

## Définition scientifique

Le plan d'analyse statistique (*statistical analysis plan*, SAP) est un document détaillant, avant l'observation des résultats, l'ensemble des analyses prévues pour répondre aux objectifs de l'étude, incluant les méthodes statistiques, les variables d'ajustement et les règles de gestion des données manquantes et des valeurs aberrantes.

## Explication approfondie

### Construire un plan d'analyse statistique a priori

Un plan d'analyse statistique rigoureux précise, avant la collecte ou l'observation des données : le critère de jugement principal et les critères secondaires, distingués clairement selon les principes développés dans la partie 03 du corpus ; les tests et modèles statistiques prévus pour chaque analyse, choisis selon les critères développés dans la partie 04 ; les variables d'ajustement envisagées pour les modèles multivariés, justifiées a priori selon leur plausibilité comme facteurs de confusion, conformément à la partie 03 ; la méthode de gestion des données manquantes et le traitement prévu des valeurs aberrantes, selon les principes développés dans la partie 04 et la partie 05 ; et la méthode de correction pour comparaisons multiples, le cas échéant, selon la partie 04. La rédaction de ce plan avant l'observation des résultats constitue la protection la plus directe contre le p-hacking et le HARKing développés dans la partie 05 du corpus.

### Le pré-enregistrement

Le dépôt public d'un protocole d'étude ou d'un plan d'analyse statistique avant le début de la collecte de données ou de l'analyse, développé dans la partie 08 du corpus, constitue une pratique de transparence de plus en plus attendue, en particulier pour les essais cliniques, où l'enregistrement dans un registre public est devenu une exigence quasi universelle des revues et comités d'éthique.

### Documenter le projet pour la reproductibilité

Une documentation rigoureuse d'un projet de recherche, tenue à jour tout au long du projet plutôt que reconstituée après coup, inclut typiquement un journal des décisions méthodologiques prises et de leur justification, un versionnage systématique du code d'analyse permettant de retracer son évolution, et une organisation claire de la structure des fichiers de données brutes, intermédiaires et finales, avec une distinction explicite entre ces différents niveaux de traitement.

### Gestion des données

La gestion rigoureuse des données couvre leur stockage sécurisé, en particulier pour des données cliniques ou génomiques sensibles soumises à des réglementations de protection des données, leur anonymisation ou pseudonymisation appropriée, et un plan explicite pour leur partage éventuel, conforme aux exigences croissantes de nombreuses revues et bailleurs de fonds en matière de disponibilité des données, développée dans la partie 08 du corpus.

### Documenter le code

Le code d'analyse doit être organisé et commenté de façon à rester compréhensible non seulement par un tiers, mais aussi par l'auteur lui-même après un délai de plusieurs mois, une situation fréquente entre le moment de l'analyse et le moment de la révision d'un manuscrit après un premier retour de reviewers. L'utilisation d'un système de contrôle de version permet de retracer l'historique des modifications apportées au code au fil du projet et facilite le partage ultérieur, en conformité avec les exigences de reproductibilité computationnelle développées dans la partie 07 du corpus.

### Préparer une publication : les grandes étapes

La préparation d'un manuscrit pour publication suit typiquement les étapes suivantes : la rédaction selon la structure et les principes développés dans la partie 09 du corpus, le choix d'une revue appropriée compte tenu de la portée et du public visé par l'étude, la vérification de la conformité aux exigences spécifiques de cette revue (format, longueur, guidelines de rapportage attendues telles que CONSORT, STROBE ou PRISMA selon le type d'étude), la relecture critique par des co-auteurs et idéalement des collègues extérieurs au projet avant soumission, la préparation des déclarations requises (conflits d'intérêts, financement, approbation éthique, disponibilité des données), et enfin la réponse structurée aux commentaires des reviewers après soumission, en s'appuyant sur la grille d'évaluation développée dans la partie 11 du corpus pour anticiper et adresser les préoccupations méthodologiques les plus probables.

### Répondre aux commentaires des reviewers

Une réponse rigoureuse aux commentaires des reviewers adresse chaque commentaire de façon explicite et point par point, en distinguant les modifications apportées au manuscrit des explications ou justifications fournies sans modification du texte lorsque le commentaire, bien que légitime, ne nécessite pas de changement substantiel. Une réponse défensive ou évasive face à un commentaire méthodologique légitime, en particulier un commentaire majeur selon la classification développée dans la partie 11 du corpus, compromet généralement les chances d'acceptation du manuscrit et, plus fondamentalement, la qualité scientifique de la version finale publiée.

## Exemple biomédical

Un chercheur planifie une étude de cohorte prospective sur l'association entre un facteur alimentaire et le risque de récidive du cancer colorectal. Avant le début du recrutement, il rédige un plan d'analyse statistique précisant le critère de jugement principal (récidive à cinq ans), les variables d'ajustement prévues (âge, stade tumoral, traitement adjuvant reçu), la méthode de gestion des données manquantes (imputation multiple si le taux de données manquantes dépasse un seuil pré-spécifié), et dépose ce protocole dans un registre public avant le début du recrutement. Cette anticipation lui permet, plusieurs années plus tard au moment de la publication, de démontrer explicitement, dans sa réponse aux reviewers, que l'analyse principale rapportée correspond exactement au plan pré-spécifié, renforçant considérablement la crédibilité de ses conclusions.

## Comment le reconnaître dans un article

La présence d'un numéro d'enregistrement de protocole ou d'essai clinique, développée dans la partie 08 du corpus, et une cohérence entre ce protocole et l'analyse effectivement publiée, constituent les signaux les plus directs qu'un plan d'analyse a été construit et respecté a priori.

## Comment détecter les erreurs associées

L'absence de tout signal de planification a priori (protocole enregistré, plan d'analyse statistique daté antérieurement à la collecte des données) pour une étude comportant de multiples analyses ou sous-groupes constitue un signal d'alerte quant au risque de p-hacking ou de HARKing développé dans la partie 05 du corpus.

## Application pratique

Pour votre prochain projet de recherche, rédigez un plan d'analyse statistique complet avant de collecter ou d'observer vos données, en suivant les éléments listés dans ce chapitre, et conservez ce document daté comme référence tout au long du projet.

## Erreurs fréquentes

Commencer l'analyse statistique d'un jeu de données sans plan préalable, en explorant successivement différentes approches jusqu'à l'obtention d'un résultat satisfaisant, une pratique qui expose directement aux erreurs développées dans la partie 05 du corpus, même en l'absence de toute intention de manipulation délibérée des résultats.

## Méthode du chercheur expérimenté

Un chercheur expérimenté rédige et date son plan d'analyse statistique avant l'observation de ses résultats, et conserve ce document comme preuve de la nature confirmatoire, plutôt qu'exploratoire, de ses analyses principales, une distinction directement utile lors de la préparation de sa réponse aux commentaires des reviewers.

## Checklist

- [ ] Un plan d'analyse statistique a-t-il été rédigé avant la collecte ou l'observation des données ?
- [ ] Ce plan précise-t-il le critère de jugement principal, les variables d'ajustement et la gestion des données manquantes ?
- [ ] Le projet a-t-il été documenté de façon continue (versionnage du code, journal des décisions méthodologiques) ?
- [ ] La préparation de la publication inclut-elle la conformité aux guidelines de rapportage appropriées au type d'étude ?

## Ce qu'il faut retenir

La rigueur d'une publication scientifique se construit très en amont de sa rédaction, à travers un plan d'analyse statistique établi a priori, une documentation continue du projet garantissant sa reproductibilité, et une préparation méthodique du manuscrit conforme aux guidelines de rapportage appropriées.

## Questions d'auto-évaluation

1. Pourquoi la rédaction d'un plan d'analyse statistique avant l'observation des résultats constitue-t-elle la protection la plus directe contre le p-hacking et le HARKing ?
2. Quels éléments une documentation rigoureuse d'un projet de recherche devrait-elle inclure pour en garantir la reproductibilité ?
3. Pourquoi une réponse défensive face à un commentaire méthodologique légitime d'un reviewer compromet-elle la qualité scientifique de la version finale publiée ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
