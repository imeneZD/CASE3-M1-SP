# ASTER : audit d'imagerie du CCR (CASE 3)
Projet du module Open Science & Free Software : la crise de la reproductibilité

## 1. Introduction
Le cancer colorectal (CCR), qui touche le côlon ou le rectum, est l’un des cancers les plus courants dans le monde. Son diagnostic repose notamment sur la coloscopie et l’imagerie, complétées par le prélèvement d’un échantillon de tissu (biopsie) pour l’examen histopathologique et les tests moléculaires des biomarqueurs visant à définir la meilleure option thérapeutique.  
EpCAM (Epithelial Cell Adhesion Molecule) est une protéine d’adhésion et de prolifération des cellules épithéliales, et une molécule oncogénique souvent exprimée par le CCR, cette protéine apparaît comme une excellente cible thérapeutique, car dans cette étude on la prend comme un biomarqueur pour repérer les cellules épithéliales tumorales (après la biopsie au laboratoire) et voir si leur marquage change avec le traitement.
Dans le cadre du programme ASTER et dans ce projet pédagogique, 2 laboratoires, le Northbridge Institute for Experimental Pharmacology évalue un traitement expérimental du cancer colorectal (CCR), et le Westhaven Centre for Scientific Reproducibility réanalyse les mêmes images de cellules épithéliales marquées par anti-EpCAM, sans refaire les essais. Ils aboutissent à des résultats contradictoires. Cette divergence pose la question de la reproductibilité.
## 2. Objectif scientifique de notre travail
Évaluer la reproductibilité et la fiabilité des analyses en réalisant une expertise afin de déterminer quelles affirmations des deux laboratoires sont soutenues par les données. Pour cela, nous quantifions les images avec Fiji, contrôlons et analysons les données avec Python, puis évaluons la traçabilité et la conformité du dossier aux principes FAIR et à l’Open Science.

## 3. Contributions
- **Membre A** : mesures dans Fiji et preuves visuelles ; exécution des commandes Git et du notebook ; décisions de nettoyage et choix des seuils.
- **Membre B** : aide aux commandes Git ; publication sur GitHub.
- **Membre C** : aide au code Python, discussion des décisions et vérification des résultats.
- **Membre D** : rédaction du README et comparaison des résultats.

## 4. Méthodes et preuves
Logiciels : Fiji (ImageJ 1.54p) pour les images ; Google Colab (Python, pandas, matplotlib) pour les données ; Git pour le suivi.

| Analyse | Paramètres retenus | Preuves |
|---------|--------------------|---------|
| IHC | Déconvolution H-DAB, canal DAB, seuil 0-200 identique pour les 9 images, image entière, % de surface | [exports](results/IHC_Results.csv), [capture exemple](results/IHC_TRT_01_threshold.png) |
| IF | Séparation des canaux, moyenne du rouge sur l'image entière, sans seuil | [export](results/IF_Results.csv), [capture exemple](results/IF_TRT_01_measure.png) |
| Vivant/mort | Seuil 80-255, taille minimale 200 px², circularité 0-1, bords exclus, sans Watershed | [comptage avant (vert)](results/VIAB_BEFORE_green_Results.csv), [avant (rouge)](results/VIAB_BEFORE_red_Results.csv), [après (vert)](results/VIAB_AFTER_green_Results.csv), [après (rouge)](results/VIAB_AFTER_red_Results.csv) |

**Test d'un choix méthodologique (seuil IHC, champ 01)**

| Borne haute | Positif (%) | Traité (%) | Diminution |
|---:|---:|---:|---:|
| 75 | 41,47 | 8,53 | 79,4 % |
| 150 | 55,55 | 26,62 | 52,1 % |
| 200 | 67,47 | 43,06 | 36,2 % |

Captures du champ positif : [75](results/test_POS_01_75.png), [150](results/test_POS_01_150.png), [200](results/IHC_POS_01_threshold.png).
Captures du champ traité : [75](results/test_TRT_01_75.png), [150](results/test_TRT_01_150.png), [200](results/test_TRT_01_200.png).

Comptage vert avant traitement : 37 objets au seuil 40, 52 au seuil 80 ([tableau](results/VIAB_test_seuils.csv)).

## 5. Rôle des contrôles et conditions de comparaison
- Les champs IHC_NEG (sans anticorps primaire) sont des contrôles techniques : ils permettent d’estimer le bruit de fond et le marquage non spécifique.
- Les champs IHC_POS (CCR non traité, marqué par anti-EpCAM) servent de référence pour évaluer la variation du marquage dans les champs traités (IHC_TRT).
- Pour comparer les images, il faut garder les mêmes conditions de marquage et d’acquisition, la même déconvolution H-DAB, le même seuil (0–200) et la même zone mesurée (image entière).

## 6. Évaluation FAIR
Les principes FAIR visent à rendre les données scientifiques faciles à trouver, accessibles, interopérables et réutilisables.

### 6.1. Findable (Facile à trouver)
Les fichiers du projet sont organisés selon leur type et leur utilisation. Les images sont identifiées selon les conditions expérimentales (négative, positive et traitée). Les résultats sont regroupés dans le dossier `results/`.
Le fichier README.md facilite la compréhension de l'organisation du projet. L'ajout de métadonnées et d'identifiants descriptifs permettrait d'améliorer la recherche des fichiers.

### 6.2. Accessible (Accessible)
Les données du projet comprennent les images originales, les fichiers CSV, les scripts et le notebook Python.
Leur dépôt sur GitHub permettrait de faciliter leur consultation et leur téléchargement. Les conditions d'accès et de partage doivent être clairement précisées.

### 6.3. Interoperable (Interopérable)
Le projet utilise des formats standards compatibles avec différents logiciels :
- TIFF : images originales.
- PNG : graphiques et captures.
- CSV : données quantitatives.
- IPYNB : notebook Python.
Ces formats permettent l'exploitation des données avec Fiji/ImageJ, Python, Google Colab et Excel. L'utilisation de noms de variables et d'unités de mesure précis facilite également leur interprétation.

Insuffisance : la métrique mean_red désigne deux méthodes différentes (avec et sans binarisation).

Conséquence : les valeurs des laboratoires ne sont pas directement comparables.

Amélioration : un dictionnaire des métriques précisant la méthode et l'unité.

### 6.4. Reusable (Réutilisable)
La réutilisation des données nécessite une documentation précise des méthodes d'analyse et des paramètres utilisés.
Pour améliorer ce principe, il est nécessaire de conserver :
- Les paramètres de traitement Fiji/ImageJ.
- Les scripts Python et les formules de calcul.
- La provenance des données.
- Les informations de calibration, lorsque disponibles.
- Une licence précisant les conditions de réutilisation.
La conservation des images originales intactes et la documentation des méthodes permettent de faciliter la reproductibilité des analyses. L'utilisation de Git permet également de suivre les modifications du projet.

Insuffisance : aucune licence, aucune calibration physique, et un export brut contenant des doublons, une valeur manquante et une valeur de 140 %.

Conséquence : réutilisation incertaine et risque d'erreur.

Amélioration : ajouter une licence, les métadonnées d'acquisition et un contrôle qualité avant partage. 

## 7. Qualité des données
| Problème | Décision |
|---|---|
| 2 doublons exacts (Northbridge IHC_NEG_01 ; Westhaven IHC_NEG_02) | Une seule copie conservée |
| 1 valeur manquante (Northbridge IHC_NEG_02) | Laissée vide, exclue de la moyenne |
| 1 valeur impossible (Westhaven IHC_TRT_03 = 140 %) | Non utilisée |

Effectifs : 34 lignes, 32 après doublons, 30 valeurs exploitables, puis 46 avec nos 16 mesures. La source n'a pas été modifiée. Conséquence : deux moyennes reposent sur n = 2.
Fichiers : [données nettoyées](results/measurements_clean.csv), [comparaison](results/comparison_all.csv).

## 8. Comparaison des résultats
**IHC (moyenne, % de surface)** ([tableau](results/ihc_summary.csv))

| Équipe | Négatif | Positif | Traité | Diminution |
|---|---:|---:|---:|---:|
| Indépendante | 0,043 | 66,40 | 47,72 | 28,14 % |
| Northbridge | 0,069 (n=2) | 66,61 | 47,98 | 27,97 % |
| Westhaven | 0,001 | 55,51 | 8,72 (n=2) | 84,30 % |

Le rapport de Westhaven annonce 9,77 % (traité) et 82,40 %, ce que l'export partagé nettoyé ne permet pas de retrouver.

![Comparaison IHC](results/figures/ihc_comparison.png)

**IF (mean_red)**

| Équipe | Négatif | Positif | Traité |
|---|---:|---:|---:|
| Indépendante | 1,58 | 64,05 | 28,81 |
| Northbridge | 1,58 | 64,05 | 28,81 |
| Westhaven (binarisé, ≥ 50 = 255) | 0,00 | 135,57 | 42,19 |

**Viabilité apparente** = vivantes / (vivantes + mortes) × 100 ([tableau](results/viability_summary.csv))

| Équipe | Avant (vivantes/mortes) | Après (vivantes/mortes) |
|---|---|---|
| Indépendante | 91,23 % (52/5) | 50,91 % (28/27) |
| Northbridge | 86,05 % (37/6) | 50,00 % (29/29) |
| Westhaven | 91,23 % (52/5) | 50,91 % (28/27) |

![Comparaison de la viabilité](results/figures/viability_comparison.png)

## 9. Verdict scientifique
- IHC : avec un seuil unique, la baisse modérée rapportée par Northbridge (27,97 %) concorde avec notre mesure (28,14 %). La baisse de 82,40 % de Westhaven n’est pas retenue, car les seuils diffèrent selon les conditions. L’ampleur reste toutefois sensible au seuil.
- IF : la méthode de Northbridge (intensité sans binarisation) est appropriée. Après binarisation, la moyenne de Westhaven ne mesure plus l’intensité du marquage.
- Viabilité : nos comptages concordent avec ceux de Westhaven (91,23 % puis 50,91 %). L’affirmation de Northbridge qu’un seuil peu restrictif conserve tous les objets n’est pas soutenue : on compte 37 objets verts au seuil 40, contre 52 au seuil 80.

1. Phrase d’interprétation de Northbridge
« Baisse modeste » : soutenue en IHC. « Un seuil peu restrictif conserve tous les objets » : non soutenue (37 objets verts au seuil 40, 52 au seuil 80).

2. Phrase d’interprétation de Westhaven
« Des seuils distincts sont adaptés à chaque condition » : non soutenue, car cela biaise la comparaison. « La moyenne binaire est l’intensité du marqueur » : non soutenue.
* Conclusion : aucun laboratoire n’est validé sur tous les points. Ces images simulées ne permettent pas de conclure à une efficacité clinique.

Rapports : [Northbridge](NORTHBRIDGE_REPORT.md), [Westhaven](WESTHAVEN_MEMO.md).

## 10. Limites
- Images simulées à but pédagogique.
- Une seule image par condition pour l'IF et la viabilité.
- Les images IHC et IF traitées sont des dérivés numériques de champs positifs : ce ne sont pas des acquisitions biologiques indépendantes.
- La diminution IHC dépend du seuil choisi (tableau de la section 4).
- Au seuil 80, des cellules faiblement marquées peuvent être manquées et certaines restent collées.
- Aucune calibration physique : surfaces en pixels².
- Les rapports des laboratoires ne déclarent que leurs principaux paramètres et ne fournissent pas de preuves visuelles, ce qui limite la vérification.

## 11. Reproduction
1. Ouvrir les images de `images/` dans Fiji et appliquer les paramètres de la section 4.
2. Reporter les valeurs dans [fiji_results.csv](fiji_results.csv).
3. Ouvrir [analysis_starter.ipynb](analysis_starter.ipynb) dans Google Colab, téléverser `measurements_raw.csv` et `fiji_results.csv`, puis « Tout exécuter ».

## 12. Assistance utilisée
Claude (Anthropic) : explications (Git, Fiji, Python), proposition et adaptation du code, reformulation de nos interprétations, aide à l'organisation des résultats, plan et brouillon de ce README. ChatGPT : aide ponctuelle.
