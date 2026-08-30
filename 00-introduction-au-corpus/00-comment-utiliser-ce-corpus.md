# Comment utiliser ce corpus

## Objectifs d'apprentissage

À la fin de ce chapitre, vous devez comprendre la philosophie pédagogique du corpus, savoir comment naviguer entre ses parties selon votre objectif du moment, et connaître les dépendances entre les concepts qui seront introduits.

## Pourquoi ce chapitre est nécessaire

Un manuel de méthodologie scientifique peut être lu de deux façons radicalement différentes : comme un cours qu'on suit du début à la fin, ou comme un ouvrage de référence qu'on consulte au moment précis où une difficulté survient. Ce corpus est conçu pour supporter les deux usages, mais il faut comprendre sa logique interne pour l'utiliser efficacement dans chacun des deux cas.

## Une philosophie en sept étapes

Chaque compétence importante du corpus est construite selon la même progression :

```text
COMPRENDRE → IDENTIFIER → VÉRIFIER → CRITIQUER → APPLIQUER → REPRODUIRE → RÉDIGER
```

**Comprendre** signifie saisir intuitivement pourquoi un concept existe et quel problème il résout. **Identifier** signifie reconnaître ce concept lorsqu'il apparaît dans un article réel, souvent sous une formulation implicite. **Vérifier** signifie contrôler que les conditions d'application du concept sont respectées dans l'étude lue. **Critiquer** signifie juger si son usage est correct et si les conclusions qui en découlent sont justifiées. **Appliquer** signifie utiliser ce raisonnement sur un nouvel article, différent de l'exemple d'apprentissage. **Reproduire** signifie être capable de refaire soi-même l'analyse ou le raisonnement dans son propre travail. **Rédiger** signifie enfin savoir formuler ce concept, ce résultat ou cette limite dans son propre article, avec le niveau de prudence scientifique approprié.

Cette progression est le fil conducteur de chaque chapitre technique du corpus. Elle explique pourquoi les chapitres ne se contentent jamais d'une définition : une définition seule permet de comprendre, mais ne permet ni d'identifier une erreur dans un article, ni de rédiger correctement.

## Structure interne d'un chapitre

La plupart des chapitres techniques suivent cette architecture, qui n'est pas arbitraire mais correspond directement à la progression en sept étapes :

1. Objectifs d'apprentissage
2. Pourquoi ce concept est important
3. Comprendre intuitivement
4. Définition scientifique
5. Explication approfondie
6. Exemple biomédical
7. Comment le reconnaître dans un article
8. Comment détecter les erreurs associées
9. Application pratique
10. Erreurs fréquentes
11. Méthode du chercheur expérimenté
12. Checklist
13. Ce qu'il faut retenir
14. Questions d'auto-évaluation
15. Références

Les chapitres courts ou synthétiques (fiches, checklists, banques de formulations) n'utilisent pas nécessairement l'intégralité de cette structure, dans la mesure où leur fonction est différente : ils servent d'outils de consultation rapide plutôt que d'apprentissage progressif.

## Dépendances entre les parties

Certaines parties du corpus supposent la maîtrise de concepts introduits précédemment. Le tableau suivant résume les dépendances principales, utile si vous choisissez une lecture non linéaire.

| Partie | Dépend fortement de |
|---|---|
| 02 Anglais scientifique | 01 (structure IMRaD) |
| 03 Méthodologie | 01 |
| 04 Biostatistiques | 03 (variables, design) |
| 05 Biais et erreurs | 03, 04 |
| 06 Analyse des figures | 04 (pour les figures statistiques), 07 (pour les figures omiques) |
| 07 Génomique et bioinformatique | 03, 04 |
| 08 Reproductibilité | 03, 04, 05, 07 |
| 09 Rédaction scientifique | 01, 02, 03, 04, 05 |
| 10 Banque de formulations | 02, 09 |
| 11 Peer review | l'ensemble des parties 01 à 09 |
| 12 Recherche scientifique | l'ensemble des parties 01 à 11 |
| 13 Checklists | synthèse de l'ensemble |
| 14 Exercices | parties correspondantes |
| 15 Projet final | l'ensemble du corpus |

## Deux parcours possibles

**Parcours de formation complète.** Suivre l'ordre numéroté des dossiers, de `00` à `15`. Ce parcours construit les compétences en spirale : chaque notion statistique ou méthodologique est d'abord rencontrée de façon intuitive dans la partie 01 ou 03, puis retravaillée techniquement dans la partie 04, puis mobilisée de façon critique dans la partie 05, puis appliquée aux figures dans la partie 06, puis à la rédaction dans la partie 09.

**Parcours de référence.** Aller directement au chapitre correspondant à la difficulté rencontrée. Par exemple, un lecteur bloqué par un hazard ratio dans une discussion peut aller directement à `04-biostatistiques/07-regression-de-cox-et-analyse-de-survie.md`, puis, si nécessaire, remonter aux prérequis indiqués dans le tableau ci-dessus.

## Ce qui n'est pas dans ce corpus

Ce corpus n'est pas un manuel de statistiques mathématiques exhaustif, ni un manuel de biologie moléculaire, ni un cours de bioinformatique appliquée avec exercices de programmation. Il emprunte à ces disciplines exactement ce qui est nécessaire pour lire, critiquer et rédiger un article scientifique biomédical. Lorsqu'un concept mathématique est introduit, il l'est avec le niveau de formalisme strictement utile à cet objectif, ni plus ni moins.

## Ce qu'il faut retenir

Ce corpus construit une compétence, pas seulement une connaissance. La compétence se mesure à une question simple, reprise dans chaque partie : face à un article que vous n'avez jamais vu, seriez-vous capable d'expliquer précisément ce que les auteurs ont fait, pourquoi ils l'ont fait, quelles sont les limites de leur raisonnement, et comment vous y prendriez-vous pour faire mieux ou pour vérifier leurs conclusions.
