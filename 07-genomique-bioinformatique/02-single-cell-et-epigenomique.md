# Single-cell et épigénomique

## Objectifs d'apprentissage

Comprendre les spécificités méthodologiques des études en transcriptomique à cellule unique et en épigénomique, et connaître les principaux points de vigilance propres à ces deux domaines.

## Pourquoi ce concept est important

La transcriptomique à cellule unique (*single-cell RNA sequencing*, scRNA-seq) et l'épigénomique se sont rapidement imposées dans la recherche biomédicale, notamment en oncologie pour caractériser l'hétérogénéité cellulaire au sein d'une tumeur. Ces techniques introduisent des sources de biais et des étapes analytiques spécifiques, distinctes de celles du RNA-seq en masse (*bulk RNA-seq*) développé au chapitre précédent.

## Comprendre intuitivement

Le RNA-seq en masse mesure une moyenne d'expression sur l'ensemble des cellules d'un échantillon, masquant l'hétérogénéité entre types cellulaires individuels. Le RNA-seq à cellule unique mesure l'expression génique cellule par cellule, révélant cette hétérogénéité, mais au prix d'une complexité technique et analytique considérablement accrue. L'épigénomique, quant à elle, ne mesure pas l'expression des gènes mais les modifications qui régulent leur activation ou leur répression, telles que la méthylation de l'ADN ou l'accessibilité de la chromatine.

## Définition scientifique

Le RNA-seq à cellule unique mesure le transcriptome de cellules individuelles isolées, permettant d'identifier des populations cellulaires distinctes au sein d'un tissu hétérogène. L'épigénomique étudie les modifications chimiques et structurelles du génome qui régulent l'expression des gènes sans modifier la séquence d'ADN elle-même, notamment la méthylation de l'ADN et les modifications des histones.

## Explication approfondie

### Spécificités techniques du single-cell RNA-seq

Les données de scRNA-seq présentent des caractéristiques statistiques distinctes des données de RNA-seq en masse, notamment une proportion très élevée de valeurs nulles dans la matrice de comptage (*dropout*), reflétant à la fois une absence réelle d'expression et une limitation technique de détection pour des transcrits faiblement exprimés dans une cellule individuelle. Cette distinction entre absence biologique réelle et limitation technique de détection est difficile à établir avec certitude et constitue une source d'incertitude propre à ce type de données, à prendre en compte dans l'interprétation des résultats.

### Contrôle qualité au niveau cellulaire

Le contrôle qualité en scRNA-seq s'effectue non seulement au niveau de l'échantillon global, comme pour le RNA-seq en masse, mais également au niveau de chaque cellule individuelle : exclusion des cellules avec un nombre de gènes détectés anormalement faible (suggérant une cellule de mauvaise qualité ou un débris cellulaire plutôt qu'une cellule intacte), ou une proportion anormalement élevée de transcrits mitochondriaux (souvent interprétée comme un signe de stress ou de mort cellulaire). Les seuils appliqués à ces filtres de qualité cellulaire influencent directement la composition de l'échantillon final analysé et doivent être explicitement rapportés et justifiés.

### Identification des populations cellulaires (clustering)

L'identification des types cellulaires présents dans un échantillon de scRNA-seq repose typiquement sur un regroupement non supervisé des cellules (*clustering*) dans un espace de dimension réduite, souvent visualisé par UMAP ou t-SNE, comme développé dans la partie 06 du corpus. L'attribution d'une identité biologique à chaque cluster identifié repose ensuite sur l'expression de gènes marqueurs connus, une étape qui comporte une part d'interprétation biologique et de choix méthodologiques (nombre de clusters retenu, seuils de résolution du clustering) susceptibles d'influencer substantiellement les conclusions de l'étude concernant la composition cellulaire de l'échantillon.

### Doublets techniques

Un artefact technique spécifique au scRNA-seq est la capture accidentelle de deux cellules ou plus dans une même unité de mesure (*doublet*), produisant un profil transcriptomique hybride pouvant être faussement interprété comme un nouveau type cellulaire ou un état de transition biologique. Des méthodes de détection computationnelle des doublets existent et leur application, ou son absence, doit être vérifiée dans les Methods.

### Épigénomique : méthylation de l'ADN

Les études de méthylation de l'ADN mesurent typiquement le niveau de méthylation à des positions spécifiques du génome, le plus souvent au niveau de dinucléotides CpG, par des techniques telles que le séquençage après conversion au bisulfite. Comme pour le RNA-seq, ces données nécessitent un contrôle qualité, une normalisation adaptée, et une correction pour comparaisons multiples compte tenu du grand nombre de positions génomiques typiquement testées simultanément.

### Épigénomique : accessibilité de la chromatine

Les techniques mesurant l'accessibilité de la chromatine, telles que l'ATAC-seq, identifient les régions du génome accessibles à la machinerie transcriptionnelle, fournissant une information complémentaire à l'expression génique elle-même sur l'état régulateur de différentes régions génomiques. L'intégration de ces données avec des données transcriptomiques, dans une approche multi-omique développée au chapitre suivant, permet une compréhension plus complète des mécanismes de régulation génique étudiés.

### Le risque de surinterprétation biologique en single-cell

Un risque méthodologique important, spécifique au scRNA-seq, est la tendance à interpréter chaque cluster identifié par une analyse computationnelle comme une entité biologique nécessairement distincte et fonctionnellement significative, alors que le nombre et la définition exacte des clusters dépendent fortement des paramètres méthodologiques choisis. Un lecteur critique reste attentif à la robustesse de la définition des populations cellulaires rapportées, par exemple à travers une validation par des marqueurs biologiques indépendants ou une cohérence à travers différents paramètres d'analyse.

## Exemple biomédical

Une étude de scRNA-seq sur des biopsies tumorales identifie douze clusters cellulaires distincts et propose que l'un d'entre eux représente une nouvelle sous-population de cellules immunitaires associée à la résistance au traitement. Un lecteur critique vérifie si ce cluster est défini par un ensemble cohérent de marqueurs biologiques connus, s'il a été validé par une méthode indépendante du même paramétrage de clustering (par exemple par cytométrie en flux ou immunohistochimie), et si le nombre total de clusters rapportés est robuste à des variations raisonnables des paramètres de l'analyse computationnelle, avant d'accepter l'existence de cette nouvelle sous-population comme une découverte biologique solide plutôt que comme un artefact de paramétrage analytique.

## Comment le reconnaître dans un article

Les Methods d'une étude de scRNA-seq décrivent typiquement les seuils de filtrage qualité au niveau cellulaire, la méthode de détection des doublets, la méthode de réduction de dimension et de clustering employée, et la méthode d'annotation des types cellulaires identifiés.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'absence de description des filtres de qualité cellulaire, l'absence de mention d'une méthode de détection des doublets, et l'attribution d'une signification biologique forte à un cluster sans validation par des marqueurs biologiques indépendants ou sans évaluation de la robustesse de ce cluster à travers différents paramètres d'analyse.

## Application pratique

Pour toute étude de scRNA-seq lue, vérifiez la présence des filtres de qualité cellulaire, de la méthode de détection des doublets, et d'une validation biologique indépendante pour toute nouvelle population cellulaire présentée comme une découverte majeure de l'étude.

## Erreurs fréquentes

Accepter l'existence d'une population cellulaire identifiée par clustering computationnel comme une entité biologique établie, sans rechercher une validation indépendante du paramétrage spécifique de l'analyse ayant conduit à son identification.

## Méthode du chercheur expérimenté

Un chercheur expérimenté distingue systématiquement, dans une étude de scRNA-seq, ce qui relève d'un résultat computationnel dépendant de paramètres d'analyse (le nombre et la définition des clusters) de ce qui relève d'une validation biologique indépendante de ces paramètres (marqueurs connus, confirmation par une autre technique).

## Checklist

- [ ] Les filtres de qualité cellulaire (nombre de gènes détectés, proportion de transcrits mitochondriaux) sont-ils explicitement décrits ?
- [ ] Une méthode de détection des doublets a-t-elle été appliquée ?
- [ ] Les populations cellulaires identifiées sont-elles validées par des marqueurs biologiques indépendants du paramétrage de clustering ?
- [ ] Pour les données de méthylation ou d'accessibilité de la chromatine, une correction pour comparaisons multiples est-elle appliquée ?

## Ce qu'il faut retenir

Le scRNA-seq et l'épigénomique introduisent des étapes de contrôle qualité et d'analyse spécifiques, en particulier au niveau de la cellule individuelle pour le scRNA-seq. L'identification computationnelle de populations cellulaires ou de motifs épigénétiques nécessite une validation biologique indépendante pour être interprétée comme une découverte robuste plutôt que comme un artefact de paramétrage analytique.

## Questions d'auto-évaluation

1. Pourquoi la proportion élevée de valeurs nulles dans les données de scRNA-seq constitue-t-elle une source d'incertitude propre à ce type de données ?
2. Pourquoi un doublet technique peut-il être faussement interprété comme un nouveau type cellulaire ou un état de transition biologique ?
3. Quelle démarche permet de distinguer un cluster cellulaire correspondant à une entité biologique réelle d'un artefact de paramétrage analytique ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md`.
