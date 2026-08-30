# Figures omiques : volcano plot, heatmap, PCA, UMAP

## Objectifs d'apprentissage

Savoir lire les figures caractéristiques des études génomiques et transcriptomiques, comprendre ce qu'elles représentent réellement, et connaître les erreurs d'interprétation fréquentes associées à chacune, en particulier pour les techniques de réduction de dimension.

## Pourquoi ce concept est important

Les figures omiques diffèrent structurellement des figures cliniques classiques : elles représentent souvent, en un seul graphique, l'information issue de milliers de variables simultanément. Leur lecture requiert une compréhension minimale de la transformation mathématique sous-jacente pour éviter une interprétation naïve et potentiellement trompeuse.

## Comprendre intuitivement

Un volcano plot combine en une seule figure l'ampleur et la significativité statistique de milliers de tests simultanés. Une heatmap représente une matrice de valeurs par un dégradé de couleurs, révélant des motifs de regroupement. Une PCA et une UMAP réduisent un espace à très grand nombre de dimensions vers un espace à deux ou trois dimensions représentable visuellement, chacune selon une logique mathématique différente qu'il est essentiel de comprendre avant d'interpréter les distances observées sur le graphique final.

## Définition scientifique

Le volcano plot représente, pour chaque variable testée (typiquement chaque gène dans une analyse d'expression différentielle), le logarithme de la valeur p (ou de la valeur p ajustée) en ordonnée contre l'ampleur du changement, généralement le logarithme du fold change, en abscisse. La heatmap représente une matrice de valeurs, typiquement des niveaux d'expression, sous forme de grille colorée, les lignes et colonnes étant souvent réorganisées par un algorithme de classification hiérarchique (*hierarchical clustering*) pour regrouper les profils similaires. L'analyse en composantes principales (PCA) est une technique de réduction de dimension linéaire projetant les données de grande dimension sur un nombre réduit d'axes (composantes principales) capturant successivement le maximum de variance des données. L'UMAP (*uniform manifold approximation and projection*) et la t-SNE (*t-distributed stochastic neighbor embedding*) sont des techniques de réduction de dimension non linéaire, privilégiant la préservation des relations de proximité locale entre observations plutôt que la variance globale.

## Explication approfondie

### Lecture d'un volcano plot

Un volcano plot combine deux axes d'information : plus un point est situé haut sur l'axe vertical, plus sa significativité statistique est forte ; plus un point est situé à gauche ou à droite sur l'axe horizontal, plus l'ampleur du changement (sous-expression ou surexpression) est importante. Les gènes ou variables les plus intéressants sont généralement ceux situés dans les coins supérieurs gauche et droit du graphique, combinant une forte significativité et une ampleur d'effet importante. Un point situé haut mais proche du centre horizontal (forte significativité mais faible ampleur de changement) correspond typiquement à une variable dont la variation est statistiquement détectée de façon fiable, souvent en raison d'un grand nombre de réplicats, mais dont l'ampleur biologique reste modeste, illustrant à nouveau la distinction entre significativité statistique et pertinence biologique développée dans la partie 04 du corpus. Le seuil de significativité représenté sur l'axe vertical doit être vérifié : il correspond idéalement à une valeur p ajustée pour comparaisons multiples, comme développé dans la partie 04 du corpus, et non à une valeur p brute non corrigée, ce qui serait inapproprié compte tenu du très grand nombre de tests généralement représentés sur ce type de figure.

### Lecture d'une heatmap

Une heatmap révèle des motifs de regroupement à travers le dégradé de couleurs et l'ordre de classification hiérarchique appliqué aux lignes et aux colonnes. La lecture critique doit prendre en compte plusieurs éléments souvent négligés : l'échelle de couleur, en particulier si les valeurs représentées sont centrées-réduites (*z-scores*) plutôt que des valeurs brutes, ce qui change fondamentalement l'interprétation d'une couleur donnée ; la méthode de classification hiérarchique employée (mesure de distance et méthode de liaison), qui peut influencer substantiellement l'apparence des regroupements visuels ; et le risque de surinterprétation d'un regroupement visuel apparent comme une découverte biologique robuste, alors qu'il peut résulter en partie du choix des paramètres de classification.

### PCA : ce que représentent réellement les axes

Dans un graphique de PCA, chaque axe (composante principale) est une combinaison linéaire des variables originales, orientée pour capturer le maximum de variance possible des données, la première composante capturant davantage de variance que la seconde, et ainsi de suite. Un point important, souvent négligé en lecture rapide : la proportion de variance totale expliquée par les deux ou trois premières composantes représentées visuellement doit être vérifiée, généralement rapportée en pourcentage sur chaque axe ; une PCA où les deux premières composantes n'expliquent qu'une faible proportion de la variance totale (par exemple moins de 20 %) représente une image très partielle et potentiellement peu représentative de la structure réelle des données de grande dimension.

### UMAP et t-SNE : le piège des distances globales

Un point statistiquement et méthodologiquement crucial concerne les techniques de réduction de dimension non linéaire comme l'UMAP et la t-SNE : contrairement à la PCA, ces méthodes sont conçues pour préserver les relations de proximité locale entre observations voisines, mais ne préservent pas nécessairement de façon fiable les distances globales entre groupes éloignés sur le graphique final. Autrement dit, la distance visuelle entre deux clusters distants sur un graphique UMAP ou t-SNE n'est pas directement interprétable comme une mesure fiable de leur dissimilarité biologique relative, contrairement à une tentation de lecture intuitive fréquente. De même, la taille apparente d'un cluster sur ces graphiques ne reflète pas nécessairement sa dispersion réelle dans l'espace de données d'origine. Ces techniques sont par ailleurs sensibles à leurs paramètres (par exemple la perplexité pour la t-SNE, le nombre de voisins pour l'UMAP), et des paramètres différents peuvent produire des configurations visuelles substantiellement différentes à partir des mêmes données sous-jacentes.

### Manhattan plot et MA plot, brièvement

Le Manhattan plot, utilisé notamment dans les études d'association pangénomique (GWAS), représente la significativité statistique (généralement -log10 de la valeur p) de chaque variant génétique testé, positionné selon sa localisation chromosomique en abscisse, produisant une silhouette caractéristique en pics rappelant une ligne d'horizon urbaine. Le MA plot, utilisé en analyse d'expression différentielle, représente le logarithme du changement d'expression (M) en fonction de l'intensité moyenne d'expression (A), permettant de repérer des biais de normalisation dépendant du niveau d'expression, un point technique développé dans la partie 07 du corpus.

## Exemple biomédical

Une étude transcriptomique présente un graphique UMAP montrant deux groupes de cellules tumorales visuellement très éloignés l'un de l'autre, et le texte interprète cette distance comme révélant une différence biologique majeure entre les deux populations cellulaires. Un lecteur critique, connaissant la limite des techniques de réduction de dimension non linéaire concernant les distances globales, reste prudent quant à l'ampleur biologique réelle suggérée par cette seule distance visuelle, et recherche des analyses statistiques complémentaires, réalisées sur les données de dimension originale plutôt que sur la projection en deux dimensions, pour quantifier réellement l'ampleur de la différence entre ces deux populations cellulaires.

## Comment le reconnaître dans un article

Ces figures sont caractéristiques des articles de génomique, transcriptomique et single-cell, généralement présentées dans les premières figures des Results pour donner une vue d'ensemble des données avant les analyses statistiques détaillées.

## Comment détecter les erreurs associées

Les signaux d'alerte incluent l'absence d'indication de la variance expliquée par les axes d'une PCA, l'interprétation d'une distance globale sur un graphique UMAP ou t-SNE comme une mesure fiable de dissimilarité biologique, un volcano plot utilisant un seuil de significativité non corrigé pour comparaisons multiples, et une heatmap sans indication claire de l'échelle de couleur utilisée (valeurs brutes ou centrées-réduites).

## Application pratique

Pour toute figure de réduction de dimension (PCA, UMAP, t-SNE) rencontrée, recherchez systématiquement la proportion de variance expliquée, lorsqu'elle est pertinente, et rappelez-vous que les distances globales entre clusters éloignés sur un graphique UMAP ou t-SNE ne sont pas directement interprétables.

## Erreurs fréquentes

Interpréter la distance entre deux clusters éloignés sur un graphique UMAP ou t-SNE comme une mesure quantitative fiable de leur dissimilarité biologique, une erreur d'interprétation particulièrement fréquente compte tenu de l'aspect visuellement intuitif mais mathématiquement trompeur de ces représentations.

## Méthode du chercheur expérimenté

Un chercheur expérimenté ne tire jamais de conclusion quantitative d'une distance visuelle sur un graphique de réduction de dimension non linéaire, et recherche systématiquement une quantification statistique complémentaire réalisée sur les données de dimension originale pour appuyer toute interprétation biologique d'un regroupement visuel observé.

## Checklist

- [ ] Le seuil de significativité d'un volcano plot correspond-il à une valeur p ajustée pour comparaisons multiples ?
- [ ] La proportion de variance expliquée par les axes d'une PCA est-elle indiquée et suffisamment élevée pour être représentative ?
- [ ] Une interprétation de distance globale sur un graphique UMAP ou t-SNE est-elle appuyée par une quantification statistique complémentaire ?
- [ ] L'échelle de couleur d'une heatmap (valeurs brutes ou centrées-réduites) est-elle clairement indiquée ?

## Ce qu'il faut retenir

Les figures omiques reposent sur des transformations mathématiques spécifiques qu'il faut comprendre pour éviter une interprétation naïve. La distance visuelle entre points ou clusters sur un graphique de réduction de dimension non linéaire, en particulier UMAP et t-SNE, n'est pas directement interprétable comme une mesure fiable de dissimilarité biologique globale.

## Questions d'auto-évaluation

1. Pourquoi le seuil de significativité représenté dans un volcano plot doit-il idéalement correspondre à une valeur p ajustée plutôt qu'à une valeur p brute ?
2. Pourquoi la distance entre deux clusters éloignés sur un graphique UMAP n'est-elle pas directement interprétable comme une mesure de dissimilarité biologique ?
3. Que signale une PCA dont les deux premières composantes n'expliquent qu'une faible proportion de la variance totale des données ?

## Références

Voir `references/01-references-methodologiques-et-guidelines.md` et la partie 07 du corpus pour le développement complet des pipelines analytiques omiques.
