## 1. Contexte

Projet réalisé à **l’INSA Toulouse** avec **Jospin Gambiala**, encadré par **Joseba Dalmau**.  

Ce travail s’inscrit dans le cadre d’un projet de Deep Learning appliqué à l’industrie, avec pour objectif la détection automatique de défauts visuels sur des images de câblages automobiles issues d’une base de données publique.

---

## 2. Présentation du projet

L’objectif principal du projet est de concevoir, entraîner et évaluer un modèle de Deep Learning capable de détecter des anomalies industrielles à partir d’images.

L’approche retenue repose sur un **autoencodeur convolutionnel** entraîné uniquement sur des images normales. Le modèle apprend à reconstruire ces images, puis les anomalies sont détectées à l’aide de l’**erreur de reconstruction** : une image mal reconstruite est considérée comme suspecte.

Le projet permet de réaliser :

- la conception d’une architecture de réseau de neurones (Auto-Encodeur avec couches convolutionnelles)
- l’entraînement du modèle,
- le choix des fonctions de perte (MSE, Cosine Similarity Loss...),
- l’évaluation des performances (courbe ROC, courbe Precision-Recall, score Fβ).
- la sélection d’un seuil de détection,

---

## 3. Description des fichiers du répertoire

- **Rapport-detection-anomalies-industrielles.pdf**  
  Rapport final détaillant la méthodologie, les résultats obtenus et les pistes d’amélioration.
  
- **Code-Entrainement-Evaluation-AutoEncodeur.ipynb**  
  Notebook principal contenant le code d’entraînement, d’évaluation et les tests du modèle.

- **Rapport-mi-parcours.ipynb**  
  Notebook intermédiaire présentant les premières expérimentations et analyses.

- **Liens.txt**  
  Sources du dataset et références utilisées pour le projet.
