# Reddit Success Predictor

Application web qui estime, **avant publication**, le niveau d'engagement qu'un post Reddit pourrait obtenir dans une communauté donnée, puis propose des conseils de rédaction.

**Démo en ligne : [projectdeploye-klga7eehvdrpb5evbp9cn8.streamlit.app](https://projectdeploye-klga7eehvdrpb5evbp9cn8.streamlit.app/)**

<!-- Ajouter une capture d'écran : ![Aperçu de l'application](docs/apercu.png) -->

## Ce que fait l'application

1. L'utilisateur saisit le titre et le contenu de son post et choisit une ou plusieurs communautés parmi 8 : r/fanTheories, r/unpopularopinion, r/confession, r/relationships, r/france, r/football, r/LifeProTips et r/histoire.
2. Un modèle propre à chaque communauté prédit une classe d'engagement : **FLOP, FAIBLE, BON ou VIRAL**.
3. L'application affiche des conseils pour améliorer le post (aucun si la classe prédite est VIRAL).

## Fonctionnement

```
titre + contenu
   ├─ 10 variables : heure, jour, mois, longueurs, ponctuation, majuscules, polarité VADER (titre et contenu)
   └─ embedding Sentence-BERT (all-MiniLM-L6-v2, 384 dimensions)
            │
            ▼
   vecteur de 394 variables  →  scaler  →  modèle de la communauté  →  classe
```

- **Embeddings :** le texte est découpé en segments de 200 mots, chaque segment est encodé, puis les vecteurs sont moyennés. Le modèle d'embeddings est embarqué dans le dépôt (`mon_modele_local/`), donc l'application ne télécharge rien au démarrage.
- **Modèles :** un classifieur et un scaler par communauté, sérialisés avec joblib dans `modeles/`.
- **Conseils :** ce sont des règles écrites à la main, issues de l'analyse exploratoire de chaque communauté. Elles ne sont pas produites par le modèle.

| Communauté | Classifieur |
| --- | --- |
| r/fanTheories | SVM (SVC) |
| r/france | SVM (SVC) |
| r/histoire | Régression logistique |
| r/unpopularopinion, r/confession, r/relationships, r/football, r/LifeProTips | XGBoost |

## Lancer en local

```bash
git clone https://github.com/Ghiles-Mansouri/ProjectDeploye.git
cd ProjectDeploye
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Le dossier `.devcontainer/` (Python 3.11) permet aussi de lancer l'application dans GitHub Codespaces.

## Structure du dépôt

```
app.py                  interface Streamlit et chaîne de prédiction
modeles/                8 classifieurs et 8 scalers (.joblib)
mon_modele_local/       modèle Sentence-BERT all-MiniLM-L6-v2 (≈ 90 Mo)
recommandations/        règles de conseils par communauté
requirements.txt
.devcontainer/          configuration Codespaces
```

## Limites connues

- **L'heure utilisée est celle de la prédiction.** Les variables heure, jour et mois sont lues sur l'horloge (Europe/Paris) au moment du clic, pas à la date de publication prévue.
- **Langue.** VADER est un lexique anglais et all-MiniLM-L6-v2 est surtout entraîné sur de l'anglais. Ils sont aussi appliqués aux communautés francophones (r/france, r/histoire), où les résultats sont à interpréter avec prudence.
- **Entraînement non inclus.** Le code d'entraînement, les données collectées et les métriques d'évaluation ne figurent pas encore dans ce dépôt, donc les performances ne sont pas vérifiables ici.
- **Versions non figées.** `requirements.txt` ne fixe aucune version. Or les fichiers joblib dépendent des versions de scikit-learn et XGBoost avec lesquelles ils ont été créés.
- **Poids du dépôt.** `mon_modele_local/model.safetensors` pèse environ 91 Mo, près de la limite de 100 Mo par fichier de GitHub.

<!--
À COMPLÉTER, puis dé-commenter :

## Évaluation
- Jeu de données : source, période, nombre de posts par communauté
- Définition des 4 classes (seuils)
- Découpage entraînement / validation / test et graine
- Baseline comparée, F1 macro par communauté
-->

## Stack

Python · Streamlit · scikit-learn · XGBoost · sentence-transformers · vaderSentiment · joblib · pandas · numpy
