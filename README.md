# Détection d'anomalies et reporting automatique (centrale thermique)

Projet réalisé pendant mon stage d'étude chez **TAQA Morocco** (département DPST-IT), été 2026.
École des Sciences de l'Information (ESI), Rabat, filière ICSD.

Prototype Python à **deux agents** qui surveille les indicateurs horaires d'une centrale thermique,
détecte les dérives et rédige automatiquement un rapport de suivi.

![Tableau de bord Streamlit](figures/streamlit_consultation.png)

## Fonctionnement

1. **Agent de détection** (`scripts/02_agent_detection.py`)
   - couche statistique : z-score sur moyenne mobile + seuil absolu sur les vibrations
   - couche Machine Learning : Isolation Forest (scikit-learn) sur 7 variables, score lissé sur 12 h
   - regroupement des détections en épisodes d'alerte
2. **Agent de reporting** (`scripts/03_agent_reporting.py`)
   - calcul des KPIs de la période
   - rédaction du rapport en langage naturel via l'API **Gemini 2.5 Flash**
   - export TXT + PDF, avec un mode template hors ligne si aucune clé n'est configurée
3. **Restitution** : tableau de bord **Streamlit** (consultation + pilotage du pipeline) et tableau de bord **Power BI**.

## Résultats

- **11 / 11** anomalies injectées retrouvées, pour **1 seule fausse alerte** sur 24 épisodes détectés (18 mois de données).
- Les 2 anomalies multivariées (sous les seuils univariés) ne sont détectées que par l'Isolation Forest.
- Rapport hebdomadaire généré en quelques secondes (résumé, indicateurs, anomalies, recommandations).

## Données

Les données réelles de TAQA Morocco étant confidentielles, le projet utilise un **dataset synthétique**
de 18 mois de mesures horaires (13 104 lignes, 15 variables) simulant une tranche charbon d'environ 350 MW.
Le fichier `data/anomalies_injectees.csv` sert de vérité terrain pour évaluer la détection.
Aucune donnée réelle n'est publiée.

## Structure

```
├── data/          dataset synthétique + sorties des agents (CSV)
├── notebooks/     01_analyse_exploratoire.ipynb (EDA avec Pandas / Seaborn)
├── scripts/       02_agent_detection.py, 03_agent_reporting.py, 04_pipeline.py
├── dashboard/     app_streamlit.py
├── powerbi/       dashboard_taqa.pbix, thème et guide Power BI
├── rapports/      exemples de rapports générés (TXT + PDF)
├── figures/       graphiques et captures des tableaux de bord
└── requirements.txt
```

## Installation

```bash
git clone https://github.com/REVEX04/Detection-d-anomlies-et-reporting.git
cd Detection-d-anomlies-et-reporting
python -m pip install -r requirements.txt
```

Pour le reporting via LLM, créer à la racine un fichier `.env` contenant `GEMINI_API_KEY=votre_cle`
(clé gratuite sur aistudio.google.com). Sans clé, l'agent passe automatiquement en mode template.

## Utilisation

```bash
# pipeline complet : détection + rapport sur les 7 derniers jours
python scripts/04_pipeline.py

# rapport sur une période précise
python scripts/03_agent_reporting.py --debut 2026-05-25 --fin 2026-05-31

# tableau de bord
python -m streamlit run dashboard/app_streamlit.py
```

Le tableau de bord Power BI (`powerbi/dashboard_taqa.pbix`) s'ouvre avec Power BI Desktop ;
voir `powerbi/guide_power_bi.md`.

## Aperçu Power BI

![Power BI page 1](figures/powerbi_page1.png)

## Stack

Python, Pandas, NumPy, Seaborn, Matplotlib, scikit-learn, Streamlit, Altair, ReportLab, API Gemini, Power BI (DAX).

## Auteur

**Taha Nadi** · [GitHub](https://github.com/REVEX04)
