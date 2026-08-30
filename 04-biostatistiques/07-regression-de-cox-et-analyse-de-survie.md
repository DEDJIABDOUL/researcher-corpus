# Régression de Cox et analyse de survie

## Objectifs d'apprentissage

Comprendre la logique de l'analyse de survie, savoir interpréter une courbe de Kaplan-Meier et un hazard ratio, et connaître l'hypothèse centrale du modèle de Cox ainsi que les conséquences de sa violation.

## Pourquoi ce concept est important

L'analyse de survie est omniprésente en oncologie et dans les études pronostiques, où l'outcome d'intérêt n'est pas seulement la survenue d'un événement (décès, récidive, progression), mais aussi le délai avant sa survenue. Cette dimension temporelle nécessite des méthodes statistiques spécifiques, distinctes de la régression logistique, capables de gérer la censure des données.

## Comprendre intuitivement

Dans une étude de survie, tous les sujets ne sont pas suivis pendant la même durée, et certains ne connaissent jamais l'événement étudié pendant la période d'observation, soit parce que l'étude se termine avant, soit parce qu'ils sont perdus de vue. Ignorer cette information partielle, par exemple en traitant ces sujets comme s'ils n'avaient jamais connu l'événement, biaiserait l'analyse. L'analyse de survie est construite précisément pour exploiter correctement cette information partielle, appelée censure.

## Définition scientifique

La censure (*censoring*) désigne la situation où la durée exacte jusqu'à l'événement d'intérêt n'est pas observée pour un sujet, mais où l'on sait seulement que cette durée est supérieure à une valeur connue, généralement parce que le sujet est encore suivi sans événement à la fin de l'étude ou a été perdu de vue (censure à droite, la plus fréquente). Le hazard ratio (rapport de risque instantané, HR) est la mesure d'effet produite par le modèle de régression de Cox, comparant le risque instantané de survenue de l'événement entre deux groupes ou pour une augmentation d'une unité d'une variable continue.

## Explication approfondie

### La courbe de Kaplan-Meier

La courbe de Kaplan-Meier estime, à chaque instant du suivi, la probabilité cumulée de ne pas avoir encore connu l'événement d'intérêt, en tenant compte correctement des sujets censurés à chaque étape du calcul. Chaque marche descendante de la courbe correspond à la survenue d'un ou plusieurs événements ; les sujets censurés sont généralement représentés par de petites marques verticales sur la courbe, sans faire descendre celle-ci. Comparer visuellement deux courbes de Kaplan-Meier permet d'apprécier qualitativement une différence de survie entre groupes, mais la significativité statistique de cette différence est généralement testée séparément, le plus souvent par un test du log-rank.

### Le modèle de régression de Cox

Le modèle de Cox, ou modèle des risques proportionnels, s'écrit :

$$h(t | x) = h_0(t) \times \exp(\beta_1 x_1 + \beta_2 x_2 + \dots + \beta_k x_k)$$

où h(t|x) est le risque instantané de survenue de l'événement au temps t pour un sujet de caractéristiques x, et h₀(t) est le risque de base, une fonction du temps non spécifiée, commune à tous les sujets. L'exponentielle d'un coefficient β, exp(β), donne le hazard ratio associé à une augmentation d'une unité de la variable correspondante. Un hazard ratio de 2 signifie que le risque instantané de survenue de l'événement est, à tout instant, environ deux fois plus élevé dans le groupe ou pour le niveau de variable considéré, toutes les autres variables du modèle étant maintenues constantes.

### L'hypothèse des risques proportionnels

L'hypothèse centrale du modèle de Cox est que le rapport des risques instantanés entre deux groupes reste constant au cours du temps, même si le risque de base h₀(t) varie librement. Cette hypothèse, dite des risques proportionnels (*proportional hazards assumption*), doit être vérifiée avant d'accepter la validité du modèle : une violation de cette hypothèse, par exemple si le bénéfice d'un traitement est important initialement mais s'estompe avec le temps, ou apparaît seulement tardivement, produit un hazard ratio global qui résume mal une réalité en fait beaucoup plus complexe et variable dans le temps. Des méthodes graphiques (résidus de Schoenfeld) ou statistiques permettent de tester cette hypothèse, et leur mention ou leur absence dans les Methods est un indicateur de rigueur méthodologique.

### Hazard ratio contre risque relatif

Le hazard ratio ne doit pas être confondu avec un risque relatif, bien que les deux soient parfois interprétés de façon similaire en pratique clinique. Le risque relatif compare une probabilité cumulée d'événement sur une période donnée, tandis que le hazard ratio compare un risque instantané à chaque instant, indépendamment de la durée totale de suivi. Ces deux mesures peuvent diverger, en particulier lorsque le risque de base varie fortement au cours du temps ou lorsque l'hypothèse des risques proportionnels est violée.

### Censure informative

La validité de l'analyse de survie repose sur l'hypothèse que la censure est non informative, c'est-à-dire que la probabilité d'être censuré à un instant donné n'est pas liée au risque sous-jacent de survenue de l'événement. Si les sujets perdus de vue le sont pour des raisons liées à leur état de santé, par exemple un abandon de suivi lié à une aggravation clinique non enregistrée comme événement, la censure devient informative et biaise l'estimation de la survie. Cette hypothèse est rarement testable directement à partir des données disponibles et doit être évaluée de façon critique en fonction du contexte clinique de l'étude.

## Exemple biomédical

Une étude compare la survie sans progression entre deux traitements en oncologie, avec des courbes de Kaplan-Meier qui se croisent après douze mois de suivi : le nouveau traitement montre un bénéfice initial, puis une courbe moins favorable après ce délai. Un hazard ratio global de 0,85, calculé sur l'ensemble du suivi, masquerait cette évolution temporelle complexe et suggérerait à tort un bénéfice modeste mais constant, alors que l'hypothèse des risques proportionnels est manifestement violée par ce croisement des courbes. Un lecteur critique, en observant le croisement visuel des courbes, sait qu'un hazard ratio unique résume mal cette situation et recherche si les auteurs ont testé et discuté l'hypothèse des risques proportionnels ou proposé une analyse stratifiée par période de suivi.

## Comment le reconnaître dans un article

Les courbes de Kaplan-Meier figurent généralement en figure principale des Results des études de survie. Le hazard ratio, son intervalle de confiance et la valeur p du test du log-rank ou du modèle de Cox sont rapportés dans le texte ou un tableau associé. La vérification de l'hypothèse des risques proportionnels, lorsqu'elle est mentionnée, figure généralement dans les Methods ou en matériel supplémentaire.

## Comment détecter les erreurs associées

Un signal d'alerte est la présence de courbes de Kaplan-Meier qui se croisent visiblement, accompagnées d'un hazard ratio unique non accompagné d'une discussion de l'hypothèse des risques proportionnels. Un autre signal est la confusion, dans le texte de la discussion, entre hazard ratio et risque relatif, employés de façon interchangeable sans distinction.

## Application pratique

Pour toute courbe de Kaplan-Meier rencontrée, observez si les courbes comparées se croisent à un moment quelconque du suivi, et si tel est le cas, recherchez explicitement une discussion de l'hypothèse des risques proportionnels avant d'accepter le hazard ratio global rapporté comme un résumé fidèle de la différence de survie entre groupes.

## Erreurs fréquentes

Interpréter un hazard ratio comme s'il s'agissait directement d'un risque relatif sur toute la durée de suivi, alors qu'il représente un rapport de risques instantanés, supposé constant dans le temps sous l'hypothèse des risques proportionnels.

## Méthode du chercheur expérimenté

Un chercheur expérimenté regarde toujours si les courbes de Kaplan-Meier se croisent avant de lire le hazard ratio rapporté, car ce croisement visuel est le signal le plus direct et le plus accessible d'une possible violation de l'hypothèse des risques proportionnels.

## Checklist

- [ ] Les sujets censurés sont-ils correctement représentés sur la courbe de Kaplan-Meier ?
- [ ] L'hypothèse des risques proportionnels a-t-elle été vérifiée et discutée ?
- [ ] Les courbes comparées se croisent-elles, et si oui, cette situation est-elle discutée ?
- [ ] Le hazard ratio est-il interprété correctement, sans confusion avec un risque relatif ?
- [ ] La censure est-elle raisonnablement non informative compte tenu du contexte clinique de l'étude ?

## Ce qu'il faut retenir

L'analyse de survie exploite l'information partielle apportée par les sujets censurés. Le hazard ratio issu du modèle de Cox repose sur l'hypothèse des risques proportionnels, dont la violation, souvent visible par un croisement des courbes de Kaplan-Meier, compromet l'interprétation d'un hazard ratio global unique.

## Questions d'auto-évaluation

1. Qu'est-ce que la censure, et pourquoi l'analyse de survie est-elle spécifiquement construite pour la gérer ?
2. Quelle est l'hypothèse centrale du modèle de Cox, et quel signal visuel simple permet d'en suspecter la violation ?
3. En quoi un hazard ratio diffère-t-il conceptuellement d'un risque relatif ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
