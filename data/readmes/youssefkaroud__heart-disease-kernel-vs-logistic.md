# Nettoyer les données améliore-t-il la prédiction ?

**Régression par noyau et régression logistique sur un corpus cardiologique multicentrique**

Projet de Machine Learning — **ISIKEF, Université de Jendouba**, L3 Génie Logiciel, groupe D
Hazem Ben Ali · Youssef Karoud · Mouadh Chebbi

---

## En une phrase

Sur 920 patients coronariens issus de quatre centres, nous comparons deux façons de poser la même question
clinique : estimer un **degré** de sévérité, ou prédire la **présence** de la maladie. Le nettoyage des
données, réputé indispensable, aide bien moins qu'attendu et **dégrade franchement les classifieurs à
noyau** ; aucune architecture à noyau ne bat par ailleurs une régression linéaire de façon significative.

C'est un résultat négatif, et il est documenté comme tel : trois preuves convergentes, des tests statistiques
appariés et un diagnostic géométrique du noyau qui explique *pourquoi*.

## Résultats principaux

Voie A — régression (cible : degré de sévérité de 0 à 4, après nettoyage)

| Modèle | RMSE (VC, 10 plis) | RMSE (test) | R² (test) |
|---|---|---|---|
| Régression linéaire | **0,8808** | 0,8268 | 0,467 |
| Régression par noyau (KRR, RBF) | 0,9206 | 0,8138 | 0,484 |
| Nadaraya–Watson (noyau gaussien) | 1,0488 | 1,0313 | 0,171 |
| *KRR réglé (α = 0,1 ; γ = 0,003)* | 0,8745 | **0,8062** | **0,493** |

Le linéaire bat les deux modèles à noyau de façon significative (Wilcoxon apparié : p = 0,0039 et p = 0,0020).
Le « gain » du KRR réglé s'explique par une dégénérescence : à γ = 0,003, le nombre effectif de voisins vaut
732 sur 734, c'est-à-dire que le modèle redevient linéaire.

Voie B — classification (cible : malade si degré > 0, après nettoyage)

| Modèle | ROC-AUC (VC) | ROC-AUC (test) | Brier (test) |
|---|---|---|---|
| Régression logistique (L2) | 0,8834 | 0,9266 | 0,1105 |
| Régression logistique à noyau (Nystroem RBF) | 0,8729 | 0,9176 | 0,1188 |
| SVM à noyau RBF | 0,8754 | 0,9142 | 0,1157 |
| **SVM à noyau RBF réglé (C = 10 ; γ = 0,003)** | **0,8841** | **0,9256** | **0,1108** |

Le réglage du SVM apporte un point d'AUC en validation, sans que ce gain soit significatif (p = 0,084) ; la comparaison directe avec la régression logistique donne p = 0,2754. Les deux modèles sont donc équivalents, et nous retenons la logistique, plus simple et directement probabiliste.

Effet du nettoyage (avant → après, mêmes plis)

| Tâche | Modèle | Avant | Après | p (Wilcoxon) |
|---|---|---|---|---|
| Régression | linéaire | 0,8748 | 0,8808 | 0,557 |
| Classification | logistique | 0,8788 | 0,8834 | 0,137 |
| Classification | Nystroem | 0,8911 | 0,8729 | **0,004** |
| Classification | SVM | 0,8919 | 0,8754 | **0,002** |

Diagnostic du noyau (pourquoi le RBF n'aide pas) : en dimension 13, la distance au carré moyenne entre deux
patients vaut 26,04 et le nombre effectif de voisins 485 sur 734 (66 %) — le noyau est presque plat, il ne voit
aucune structure locale à exploiter.

![Effet du nettoyage sur les six modèles](figures/fig05_effet_nettoyage.png)

*Validation croisée appariée, dix plis : le nettoyage déplace peu la régression linéaire et la logistique, mais dégrade nettement les deux architectures à noyau.*

![Diagnostic du noyau RBF](figures/fig14_pont_regression_classification.png)

*Le pont entre les deux voies : la prédiction continue de la voie A et la probabilité de la voie B sont corrélées à 0,992. Les deux formulations exploitent la même information, ce qui déplace le débat vers la fonction de perte et le seuil.*

## Le protocole, en quatre règles

1. **Une seule séparation** 80/20 stratifiée (734 / 184 patients), graine 42, faite avant tout traitement. La
   réserve n'est consultée qu'une fois, pour le tableau de test.
2. **Aucune fuite** : imputation, encodage et standardisation sont dans un `Pipeline` ajusté *dans* chaque pli ;
   les hyperparamètres et le seuil de décision sont choisis sur l'entraînement seul.
3. **Dix plis appariés** : les six modèles voient exactement les mêmes découpages, ce qui autorise des tests de
   Wilcoxon sur les différences pli par pli (avec dix plis, p = 0,002 est le plancher de résolution).
4. **Traçabilité** : chaque chiffre du rapport est produit par le carnet et exporté dans `results/`. Aucune
   valeur n'est saisie à la main.

## Contenu du dépôt

```
heart_disease_kernel_vs_logistic.ipynb   le carnet, 62 cellules, exécuté de bout en bout (0 erreur)
report/rapport.pdf                       le rapport, 15 pages
slides/soutenance.pptx                   la soutenance, 14 diapositives
docs/cours_machine_learning.pdf          un cours de 43 pages écrit à partir du projet
results/                                 12 fichiers CSV/JSON : toutes les valeurs citées
figures/                                 17 figures PNG, régénérées par le carnet
data/raw/                                le corpus UCI et ses quatre fichiers d'origine
src/                                     les générateurs du carnet, du rapport et des diapositives
```

## Exécuter le carnet

```bash
python -m venv .venv && source .venv/bin/activate      # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab heart_disease_kernel_vs_logistic.ipynb     # puis « Run All »
```

L'exécution complète prend quelques minutes et réécrit `figures/` et `results/`. Si `data/raw/` est absent, le
corpus est retéléchargé depuis l'UCI. Versions utilisées : Python 3.11, scikit-learn 1.6.1, pandas 2.2.3,
graine 42 partout.

Pour reconstruire les documents (`report/`, `slides/`, `docs/`), voir `requirements-docs.txt` et les scripts de
`src/`.

## Les données

*Heart Disease*, UCI Machine Learning Repository, identifiant 45 —
<https://archive.ics.uci.edu/dataset/45/heart+disease>. Quatre centres : Cleveland, Budapest, Zurich, Long Beach
VA. 920 patients, 13 variables prédictives, cible ordinale de 0 à 4. Le corpus est public ; voir `data/README.md`
pour la provenance exacte et les conditions d'utilisation.

## Ce que ce projet montre

- Comparer des modèles sans protocole commun ne veut rien dire : ici, changer le prétraitement suffit à faire
  bouger l'AUC de 1,7 point, et à inverser le classement.
- Un noyau RBF n'est pas un avantage en soi ; sur des données tabulaires de cette taille, il se comporte comme un
  modèle global, et le diagnostic géométrique permet de le prouver au lieu de le supposer.
- Un résultat négatif bien mesuré vaut un résultat positif : il indique où le travail suivant doit porter —
  validation externe, modèle ordinal, calibration par centre.

## Auteurs

Projet réalisé en trinôme à **ISIKEF — Université de Jendouba**, L3 Génie Logiciel, groupe D, novembre 2026.

- **Hazem Ben Ali**
- **Youssef Karoud** — [GitHub](https://github.com/youssefkaroud) · [LinkedIn](https://www.linkedin.com/in/youssef-karoud)
- **Mouadh Chebbi**

Code sous licence MIT (voir `LICENSE`) ; données sous les conditions de l'UCI.

---

<details>
<summary><b>English summary</b> (for LinkedIn and international readers)</summary>

On 920 coronary patients from four hospital centres, we compare two formulations of the same clinical question:
estimating a **severity degree** (kernel ridge regression, Nadaraya–Watson, linear baseline) and predicting the
**presence** of disease (logistic regression, Nystroem kernel logistic, RBF SVM). Using one stratified 80/20
split, ten paired folds, and pipelines fitted inside each fold, we find that (i) no kernel model significantly
beats a regularised linear model (p = 0.0039 and p = 0.0020 in favour of the linear one), (ii) standard data
cleaning *hurts* rather than helps when applied to kernel classifiers (AUC 0.8919 → 0.8754, p = 0.002), and
(iii) the tuned kernel's apparent gain is degenerate — at γ = 0.003, the effective number of neighbours is
732 out of 734, i.e. the model has collapsed back to a linear one. Every number in the report is produced by the
notebook and exported to `results/`.

Stack: Python, scikit-learn, pandas, matplotlib. Report and slides in French.

</details>
