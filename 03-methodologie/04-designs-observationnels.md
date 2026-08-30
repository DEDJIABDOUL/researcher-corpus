# Les designs observationnels

## Objectifs d'apprentissage

Distinguer les principaux designs d'études observationnelles, comprendre ce que chacun permet et ne permet pas d'établir, et savoir identifier rapidement le design employé dans un article à partir de sa section Methods.

## Pourquoi ce concept est important

Le design d'une étude détermine directement le type de conclusion qu'elle peut légitimement soutenir. Un même résultat statistique n'a pas la même force probante selon qu'il provient d'une étude transversale, d'une étude cas-témoins ou d'une étude de cohorte prospective. Confondre ces designs, ou ignorer leurs limites respectives, est une source fréquente de surinterprétation.

## Comprendre intuitivement

Une étude observationnelle observe des sujets tels qu'ils se présentent, sans que le chercheur n'attribue lui-même l'exposition étudiée, contrairement à un essai contrôlé où l'exposition est assignée par le chercheur, typiquement de façon randomisée. Les différents designs observationnels se distinguent principalement par le sens dans lequel on parcourt le temps par rapport à l'exposition et à l'outcome, et par la façon dont les sujets sont sélectionnés.

## Définition scientifique

Une étude observationnelle (*observational study*) est une étude dans laquelle le chercheur observe des associations entre exposition et outcome sans intervenir sur l'attribution de l'exposition. Les principaux designs observationnels sont l'étude transversale, l'étude cas-témoins, l'étude de cohorte prospective et l'étude de cohorte rétrospective.

## Explication approfondie

### Étude transversale (cross-sectional study)

Une étude transversale mesure exposition et outcome simultanément, à un instant donné, dans un échantillon de la population. Elle permet d'estimer une prévalence et d'observer des associations, mais ne permet pas d'établir la séquence temporelle entre exposition et outcome, ce qui limite fortement sa capacité à suggérer une relation causale. Elle est rapide et peu coûteuse à réaliser, ce qui en fait un design fréquent pour des études exploratoires.

### Étude cas-témoins (case-control study)

Une étude cas-témoins sélectionne des sujets sur la base de leur outcome : des cas (sujets atteints de la condition étudiée) et des témoins (sujets non atteints), puis compare rétrospectivement leur exposition passée. Ce design est particulièrement adapté à l'étude de maladies rares, car il ne nécessite pas de suivre une large cohorte pour observer un nombre suffisant de cas. Il est en revanche particulièrement sensible au biais de rappel (*recall bias*, développé dans la partie 06 du corpus) lorsque l'exposition est mesurée par déclaration rétrospective, et au biais de sélection des témoins, dont le choix influence directement la validité des comparaisons.

### Étude de cohorte prospective (prospective cohort study)

Une étude de cohorte prospective suit dans le temps un groupe de sujets exposés et non exposés, initialement indemnes de l'outcome, jusqu'à l'apparition de cet outcome. Ce design respecte la séquence temporelle exposition puis outcome, ce qui renforce la plausibilité d'une interprétation causale par rapport à une étude transversale, sans pour autant l'établir de façon certaine en l'absence de randomisation de l'exposition. Il permet d'estimer directement une incidence et un risque relatif. Il est en revanche coûteux, long, et exposé à un biais d'attrition si une proportion importante de sujets est perdue de vue au cours du suivi.

### Étude de cohorte rétrospective (retrospective cohort study)

Une étude de cohorte rétrospective reconstitue, à partir de données déjà existantes (dossiers médicaux, registres, bases de données administratives), une cohorte de sujets exposés et non exposés à un moment passé, et observe si l'outcome est survenu depuis, souvent jusqu'au moment présent. Elle conserve la logique temporelle exposition puis outcome, mais dépend de la qualité et de la complétude des données historiques disponibles, ce qui introduit des risques spécifiques de biais de mesure et de données manquantes.

### Tableau comparatif

| Design | Sens temporel | Point fort | Limite principale |
|---|---|---|---|
| Transversale | Exposition et outcome simultanés | Rapide, peu coûteuse | Ne permet pas d'établir la séquence temporelle |
| Cas-témoins | Rétrospectif, part de l'outcome | Adaptée aux maladies rares | Biais de rappel, choix des témoins |
| Cohorte prospective | Part de l'exposition, suit vers l'outcome | Estime directement l'incidence, séquence temporelle respectée | Coûteuse, longue, biais d'attrition possible |
| Cohorte rétrospective | Part de l'exposition passée, remonte vers l'outcome via des données existantes | Moins coûteuse qu'une cohorte prospective | Dépend de la qualité des données historiques |

### Ce qu'aucun de ces designs ne permet d'établir seul

Même le design le plus robuste parmi les designs observationnels, la cohorte prospective, ne permet pas d'établir formellement une relation causale, en raison de la possibilité toujours présente d'un facteur de confusion non mesuré ou mal mesuré (*confusion résiduelle*, *residual confounding*). Seule la randomisation de l'exposition, propre aux essais contrôlés randomisés développés au chapitre suivant, neutralise en théorie les facteurs de confusion connus et inconnus, en les répartissant également entre les groupes comparés.

## Exemple biomédical

Une étude examine l'association entre exposition professionnelle à un solvant chimique et incidence de leucémie. Un design cas-témoins comparerait des patients atteints de leucémie à des témoins indemnes, en interrogeant rétrospectivement leur exposition professionnelle passée, avec un risque de biais de rappel si les patients atteints se souviennent différemment de leur exposition que les témoins. Un design de cohorte prospective suivrait des travailleurs exposés et non exposés au solvant sur plusieurs années, en observant l'incidence de leucémie dans chaque groupe, avec un contrôle temporel plus solide mais un coût et une durée bien supérieurs.

## Comment le reconnaître dans un article

Le design est généralement annoncé explicitement dans le titre ou dans la première phrase des Methods. En son absence, il se déduit de la façon dont les sujets ont été sélectionnés : sur la base de leur outcome (cas-témoins), sur la base de leur exposition suivie dans le temps (cohorte), ou à un instant unique (transversale).

## Comment détecter les erreurs associées

Le signal d'alerte le plus fréquent est l'emploi d'un vocabulaire causal (*causes*, *leads to*, *increases the risk of*) dans la discussion d'une étude transversale ou cas-témoins, designs qui ne permettent normalement d'établir qu'une association, pas une relation temporelle ni causale certaine.

## Application pratique

Pour chaque étude observationnelle lue, identifiez explicitement le design employé et évaluez si le vocabulaire interprétatif utilisé en discussion, selon l'échelle de prudence présentée dans la partie 02 du corpus, est cohérent avec ce que ce design permet réellement d'établir.

## Erreurs fréquentes

Confondre étude de cohorte rétrospective et étude cas-témoins, alors que la première part de l'exposition et remonte vers l'outcome tandis que la seconde part de l'outcome et remonte vers l'exposition, ce qui a des implications directes sur le calcul de la mesure d'effet appropriée (risque relatif pour une cohorte, odds ratio pour une étude cas-témoins), développées dans la partie 04 du corpus.

## Méthode du chercheur expérimenté

Un chercheur expérimenté identifie le design en une phrase avant de lire le reste des Methods, car cette identification détermine immédiatement le registre de prudence attendu dans l'interprétation des résultats, avant même d'avoir vu ces résultats.

## Checklist

- [ ] Le design de l'étude est-il clairement identifié ?
- [ ] La séquence temporelle entre exposition et outcome est-elle respectée par ce design ?
- [ ] Le vocabulaire interprétatif employé en discussion est-il cohérent avec ce que ce design permet d'établir ?
- [ ] Les limites propres à ce design (biais de rappel, biais de sélection des témoins, biais d'attrition) sont-elles discutées ?

## Ce qu'il faut retenir

Chaque design observationnel offre un niveau de preuve différent, déterminé principalement par la séquence temporelle entre exposition et outcome et par le mode de sélection des sujets. Aucun design observationnel, y compris la cohorte prospective, n'établit formellement une causalité en l'absence de randomisation de l'exposition.

## Questions d'auto-évaluation

1. Pourquoi une étude cas-témoins est-elle particulièrement adaptée à l'étude d'une maladie rare ?
2. Quelle est la différence fondamentale, en termes de sens temporel, entre une cohorte prospective et une cohorte rétrospective ?
3. Pourquoi même une cohorte prospective bien menée ne permet-elle pas d'établir formellement une causalité ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`, notamment la guideline STROBE pour le rapportage des études observationnelles.
