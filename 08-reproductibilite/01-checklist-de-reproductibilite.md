# Checklist de reproductibilité

## Objectifs d'apprentissage

Disposer d'un cadre synthétique et transversal pour évaluer la reproductibilité d'une étude biomédicale, au-delà du seul contexte bioinformatique développé dans la partie 07 du corpus.

## Pourquoi ce concept est important

La reproductibilité est une exigence fondamentale de la méthode scientifique : un résultat qui ne peut être reproduit par d'autres chercheurs, dans les mêmes conditions, ne peut pas être considéré comme un savoir scientifique établi. La difficulté de réplication d'une proportion substantielle de résultats publiés en sciences biomédicales, documentée dans la littérature méthodologique, justifie une évaluation systématique de la reproductibilité de toute étude avant de lui accorder une confiance élevée.

## Comprendre intuitivement

La reproductibilité se décline en plusieurs niveaux distincts, souvent confondus mais conceptuellement différents : la capacité à obtenir le même résultat numérique à partir des mêmes données brutes en suivant la même analyse (reproductibilité computationnelle, développée dans la partie 07), la capacité à obtenir un résultat similaire en refaisant l'étude avec de nouvelles données mais le même protocole (réplication), et la capacité à observer un effet similaire dans un contexte différent, une population différente ou avec une méthode légèrement différente (généralisabilité, ou réplication conceptuelle).

## Définition scientifique

La reproductibilité (*reproducibility*) désigne, au sens le plus strict, la capacité à obtenir le même résultat à partir des mêmes données en suivant la même méthode d'analyse. La réplication (*replicability*) désigne la capacité à obtenir un résultat similaire en réalisant une nouvelle étude indépendante, avec de nouvelles données, suivant un protocole similaire.

## Explication approfondie

### Les cinq dimensions de la checklist de reproductibilité

**Données.** Les données brutes ou suffisamment prétraitées ayant servi à l'analyse sont-elles disponibles, publiquement ou sur demande raisonnable ? Sont-elles accompagnées de métadonnées suffisantes pour comprendre leur structure et leur origine ?

**Code.** Le code source utilisé pour l'analyse statistique ou computationnelle est-il disponible ? Est-il suffisamment documenté pour être compris et exécuté par un tiers ?

**Environnement computationnel.** Les versions des logiciels et librairies employés sont-elles précisées ? Un environnement figé (conteneur, gestionnaire de dépendances) est-il fourni pour garantir l'identité de l'environnement d'exécution ?

**Méthodes.** Le protocole expérimental ou d'analyse est-il décrit avec suffisamment de détail pour permettre une réplication indépendante, incluant les critères d'inclusion et d'exclusion, les procédures de mesure, et le plan d'analyse statistique ?

**Transparence du processus de recherche.** Un protocole a-t-il été pré-enregistré avant la collecte ou l'analyse des données ? Les analyses rapportées correspondent-elles à celles annoncées a priori, ou des écarts sont-ils explicitement signalés et justifiés ?

### Reproductibilité computationnelle contre réplication scientifique

Il est important de ne pas confondre ces deux notions dans l'évaluation critique d'une étude. Une étude peut être parfaitement reproductible sur le plan computationnel, c'est-à-dire que toute personne disposant des mêmes données obtiendrait exactement le même résultat numérique en suivant le même code, tout en souffrant de biais méthodologiques importants qui rendraient une réplication indépendante, avec de nouvelles données, susceptible de produire un résultat différent. La reproductibilité computationnelle est une condition nécessaire mais non suffisante à la confiance scientifique globale accordée à un résultat.

### Pré-enregistrement des protocoles

Le pré-enregistrement (*pre-registration*) consiste à déposer publiquement, avant la collecte ou l'analyse des données, le protocole détaillé d'une étude, incluant ses hypothèses, son plan d'analyse statistique et ses critères de définition des variables. Cette pratique, développée plus en détail dans la partie 12 du corpus, constitue la protection la plus directe contre le p-hacking et le HARKing développés dans la partie 05 du corpus, en fixant publiquement les intentions analytiques avant l'observation des résultats.

### Les registres d'essais cliniques

Pour les essais contrôlés randomisés, l'enregistrement dans un registre public d'essais cliniques avant le début du recrutement est devenu une exigence quasi universelle des revues biomédicales et des comités d'éthique. La comparaison entre le protocole initialement enregistré et les analyses effectivement publiées est un exercice de lecture critique précieux, permettant de détecter d'éventuels écarts non signalés, tels qu'un changement de critère de jugement principal ou l'ajout d'analyses non prévues initialement.

## Exemple biomédical

Un article rapporte les résultats d'un essai clinique testant un nouveau traitement, avec un critère de jugement principal présenté comme étant la survie globale à deux ans. Un lecteur consultant le registre public d'essais cliniques correspondant, identifié par son numéro d'enregistrement généralement mentionné dans les Methods, découvre que le critère de jugement principal initialement enregistré était en réalité la survie sans progression, et que la survie globale, non significative dans l'article publié n'apparaissant qu'en critère secondaire dans le protocole initial, a été promue au rang de résultat principal mis en avant dans l'abstract. Ce type d'écart, repérable uniquement par la consultation du registre, constitue un signal fort de possible sélection sélective des résultats rapportés.

## Comment le reconnaître dans un article

Rechercher une section « data availability », « code availability » ou « data and code availability statement », généralement située en fin d'article, ainsi qu'un numéro d'enregistrement de protocole ou d'essai clinique, généralement mentionné dans les Methods ou en fin d'abstract.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'absence de toute déclaration de disponibilité des données et du code, l'absence de numéro d'enregistrement pour un essai clinique, et, lorsque ce numéro est disponible, un écart non expliqué entre le protocole enregistré et l'analyse effectivement publiée.

## Application pratique

Pour tout essai clinique lu, recherchez systématiquement le numéro d'enregistrement et, si le temps le permet, consultez le registre correspondant pour comparer le critère de jugement principal initialement enregistré à celui effectivement mis en avant dans l'article publié.

## Erreurs fréquentes

Ne pas distinguer la reproductibilité computationnelle de la réplication scientifique, et accepter qu'une étude parfaitement documentée sur le plan computationnel est nécessairement exempte de biais méthodologiques susceptibles de compromettre sa réplication par une étude indépendante.

## Méthode du chercheur expérimenté

Un chercheur expérimenté vérifie systématiquement, pour tout essai clinique, la cohérence entre le protocole enregistré publiquement et les résultats effectivement publiés, une vérification simple mais rarement effectuée par la majorité des lecteurs, et pourtant particulièrement révélatrice de la rigueur ou de la sélectivité du rapportage des résultats.

## Checklist

- [ ] Les données sont-elles disponibles, publiquement ou sur demande ?
- [ ] Le code est-il disponible et documenté ?
- [ ] L'environnement computationnel (versions logicielles) est-il précisé ?
- [ ] Le protocole a-t-il été pré-enregistré, et les analyses publiées y correspondent-elles ?
- [ ] Pour un essai clinique, un numéro d'enregistrement est-il fourni et cohérent avec le contenu de l'article publié ?

## Ce qu'il faut retenir

La reproductibilité se décline en plusieurs dimensions distinctes : computationnelle, méthodologique et liée à la transparence du processus de recherche. Une reproductibilité computationnelle parfaite ne garantit pas l'absence de biais méthodologiques susceptibles de compromettre la réplication d'un résultat par une étude indépendante.

## Questions d'auto-évaluation

1. Quelle différence sépare la reproductibilité computationnelle de la réplication scientifique ?
2. Pourquoi le pré-enregistrement d'un protocole constitue-t-il une protection efficace contre le p-hacking et le HARKing ?
3. Comment la consultation d'un registre d'essais cliniques peut-elle révéler une sélection sélective des résultats rapportés dans un article publié ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`, notamment le manifeste pour une science reproductible et les registres publics d'essais cliniques.
