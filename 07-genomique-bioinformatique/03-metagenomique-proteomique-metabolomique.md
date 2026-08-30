# Métagénomique, protéomique et métabolomique

## Objectifs d'apprentissage

Connaître les principes et les points de vigilance spécifiques à trois domaines omiques complémentaires à la génomique et à la transcriptomique, en particulier les questions de contrôle qualité et de quantification propres à chacun.

## Pourquoi ce concept est important

Ces trois domaines, bien que moins fréquemment rencontrés que la génomique et la transcriptomique dans la littérature biomédicale générale, se développent rapidement, notamment autour du microbiote en métagénomique et des biomarqueurs protéiques ou métaboliques en oncologie. Chacun présente des sources d'erreur et des considérations de qualité de données distinctes.

## Comprendre intuitivement

La métagénomique séquence l'ensemble du matériel génétique présent dans un échantillon environnemental ou biologique complexe, comme le microbiote intestinal, sans culture préalable des micro-organismes. La protéomique mesure les protéines présentes dans un échantillon, un niveau d'analyse plus proche du phénotype fonctionnel que la seule expression génique. La métabolomique mesure les petites molécules métaboliques, reflétant l'état fonctionnel et métabolique le plus immédiat d'un système biologique.

## Définition scientifique

La métagénomique (*metagenomics*) est l'étude du matériel génétique collectif d'une communauté microbienne, prélevé directement dans son environnement. La protéomique (*proteomics*) est l'étude systématique des protéines exprimées dans une cellule, un tissu ou un organisme. La métabolomique (*metabolomics*) est l'étude systématique des petites molécules métaboliques présentes dans un système biologique.

## Explication approfondie

### Métagénomique : approche par amplicon et approche shotgun

Deux approches principales coexistent en métagénomique. Le séquençage ciblé d'un gène marqueur, typiquement le gène de l'ARN ribosomal 16S pour les bactéries, permet une identification taxonomique relativement économique mais offre une résolution limitée, généralement au niveau du genre plutôt que de l'espèce ou de la souche, et ne renseigne pas directement sur le potentiel fonctionnel des micro-organismes identifiés. Le séquençage métagénomique shotgun séquence l'ensemble du matériel génétique de l'échantillon, offrant une résolution taxonomique plus fine et un accès direct au contenu fonctionnel (gènes présents), au prix d'un coût de séquençage substantiellement plus élevé et d'une complexité analytique accrue.

### Mesures de diversité en métagénomique

Les études de microbiote rapportent typiquement deux types de mesures de diversité : la diversité alpha, mesurant la diversité au sein d'un échantillon donné (nombre d'espèces présentes et leur répartition relative), et la diversité bêta, mesurant la dissimilarité de composition entre plusieurs échantillons. L'interprétation de ces mesures nécessite de connaître la méthode de calcul employée, différents indices de diversité alpha (Shannon, Simpson) ou de distance bêta (Bray-Curtis, UniFrac) capturant des aspects différents de la structure de la communauté microbienne étudiée et pouvant produire des conclusions divergentes selon le choix méthodologique.

### Contamination en métagénomique

La métagénomique est particulièrement sensible à la contamination, en raison de la faible biomasse de nombreux échantillons biologiques étudiés (par exemple des biopsies tissulaires plutôt que des échantillons fécaux riches en matériel bactérien), ce qui rend le signal biologique d'intérêt vulnérable à une contamination provenant des réactifs de laboratoire eux-mêmes, un phénomène documenté sous le terme de « kitome ». L'inclusion de contrôles négatifs (échantillons sans matériel biologique traités selon le même protocole) est une pratique de bonne qualité méthodologique particulièrement importante dans ce contexte, et son absence constitue un signal d'alerte.

### Protéomique : méthodes de quantification

Les études protéomiques reposent le plus souvent sur la spectrométrie de masse, avec des approches de quantification relative (comparant l'abondance relative de protéines entre échantillons, parfois à l'aide de marquages isotopiques) ou de quantification absolue, plus rare et plus coûteuse à mettre en œuvre. La couverture protéomique, c'est-à-dire le nombre de protéines effectivement détectées et quantifiées de façon fiable, varie considérablement selon la technique employée et doit être prise en compte dans l'évaluation de la portée des conclusions, en particulier pour les protéines peu abondantes, souvent les plus difficiles à détecter de façon fiable alors qu'elles peuvent être biologiquement importantes (facteurs de régulation, par exemple).

### Métabolomique : approche ciblée et non ciblée

Comme pour la métagénomique, la métabolomique distingue une approche ciblée, mesurant un ensemble prédéfini de métabolites connus avec une quantification précise, et une approche non ciblée, détectant le plus grand nombre possible de signaux métaboliques sans a priori sur leur identité, ce qui nécessite ensuite une étape d'identification (*annotation*) des métabolites correspondant à chaque signal détecté, une étape qui comporte une part d'incertitude et un taux variable de succès selon les bases de données et méthodes employées. Un article de métabolomique non ciblée présentant une longue liste de métabolites différentiels sans discuter le taux de confiance de leur identification mérite une lecture prudente sur ce point spécifique.

### Un point commun aux trois domaines : la dimension et les comparaisons multiples

Comme pour la génomique et la transcriptomique développées précédemment dans cette partie, ces trois domaines mesurent typiquement un grand nombre de variables (taxons microbiens, protéines, métabolites) sur un nombre plus restreint d'échantillons, ce qui réactive directement les considérations sur la situation de grande dimension et la nécessité d'une correction pour comparaisons multiples développées dans la partie 03 et la partie 04 du corpus.

## Exemple biomédical

Une étude compare la composition du microbiote intestinal entre patients répondeurs et non répondeurs à une immunothérapie, avec des échantillons prélevés dans deux centres distincts, chaque centre correspondant exclusivement à un groupe de réponse clinique. Un lecteur critique reconnaît immédiatement une situation analogue à l'effet de lot développé au premier chapitre de cette partie : le centre de prélèvement, susceptible d'introduire des différences techniques de collecte, de stockage et de traitement des échantillons, est totalement confondu avec le statut de réponse clinique étudié, rendant impossible la distinction entre une différence de microbiote réellement associée à la réponse au traitement et une simple différence technique ou géographique entre les deux centres.

## Comment le reconnaître dans un article

Les Methods d'une étude métagénomique, protéomique ou métabolomique décrivent typiquement la technique de mesure employée, la présence ou l'absence de contrôles négatifs, la méthode de traitement des données brutes, et pour la métagénomique, les indices de diversité calculés.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'absence de contrôles négatifs dans une étude métagénomique portant sur des échantillons à faible biomasse, l'absence de discussion du taux de confiance d'identification des métabolites dans une étude de métabolomique non ciblée, et une confusion entre un facteur technique (centre de prélèvement, lot d'analyse) et le groupe biologique étudié.

## Application pratique

Pour toute étude de microbiote, vérifiez systématiquement la présence de contrôles négatifs. Pour toute étude de métabolomique non ciblée, vérifiez la discussion du taux de confiance d'identification des métabolites rapportés.

## Erreurs fréquentes

Accepter une liste de taxons, protéines ou métabolites différentiels rapportés entre groupes sans vérifier si le plan expérimental de collecte des échantillons confond un facteur technique avec le groupe biologique étudié.

## Méthode du chercheur expérimenté

Un chercheur expérimenté recherche systématiquement, pour ces trois domaines omiques, la présence de contrôles techniques appropriés (contrôles négatifs en métagénomique, standards internes en protéomique et métabolomique) avant d'accepter les résultats différentiels rapportés comme fiables.

## Checklist

- [ ] Des contrôles négatifs sont-ils inclus dans une étude métagénomique, en particulier pour des échantillons à faible biomasse ?
- [ ] La méthode de quantification protéomique ou métabolomique (ciblée ou non ciblée) est-elle précisée ?
- [ ] Le taux de confiance d'identification des métabolites est-il discuté pour une approche non ciblée ?
- [ ] Un facteur technique (centre, lot) est-il confondu avec le groupe biologique étudié ?

## Ce qu'il faut retenir

La métagénomique, la protéomique et la métabolomique partagent avec la génomique et la transcriptomique le défi de la grande dimension et du risque de confusion entre facteurs techniques et groupes biologiques, tout en présentant chacune des sources spécifiques d'erreur, notamment la contamination en métagénomique et l'incertitude d'identification en métabolomique non ciblée.

## Questions d'auto-évaluation

1. Pourquoi la métagénomique est-elle particulièrement sensible à la contamination par rapport à d'autres approches omiques ?
2. Quelle différence sépare une approche métabolomique ciblée et une approche non ciblée, et quelle incertitude spécifique la seconde introduit-elle ?
3. Pourquoi le centre de prélèvement des échantillons peut-il constituer un facteur de confusion analogue à un effet de lot en séquençage ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
