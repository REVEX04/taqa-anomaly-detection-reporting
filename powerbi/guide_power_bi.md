# Guide : construire le dashboard Power BI

Version Power BI du tableau de bord Streamlit, construite sur les mêmes CSV.
Compter environ 30 minutes. Power BI Desktop est gratuit (Microsoft Store).

## 1. Importer les données

Accueil > Obtenir les données > Texte/CSV, puis importer dans l'ordre :

1. `data/detection_horaire.csv` (les mesures + résultats de détection, table principale)
2. `data/anomalies_detectees.csv` (les 24 épisodes d'alerte)
3. `data/historique_maintenance.csv` (les 27 interventions)

Pour chaque fichier, cliquer sur "Transformer les données" (pas "Charger")
pour passer par Power Query et corriger les types.

## 2. Corriger les types dans Power Query (piège important)

Les CSV utilisent le point décimal et les dates au format ISO (anglais).
Si ton Power BI est en français, il faut convertir avec la bonne locale :

- Clic droit sur l'en-tête de colonne > Modifier le type > "En utilisant les
  paramètres régionaux..." > choisir "Anglais (États-Unis)".
- À faire pour : `date` (type Date/Heure), toutes les colonnes numériques
  (type Nombre décimal), et les colonnes `anomalie`, `anomalie_stat`,
  `anomalie_ml`, `en_marche`, `regime_stable` (type Vrai/Faux ; `en_marche`
  peut rester en nombre entier 0/1, c'est même plus simple pour les mesures).
- Même chose pour `date_debut` et `date_fin` dans anomalies_detectees.

Puis Accueil > Fermer et appliquer.

## 3. Créer les mesures DAX

Onglet Modélisation > Nouvelle mesure, coller une par une :

```
Production (GWh) = SUM(detection_horaire[puissance_MW]) / 1000
```

```
Puissance moyenne (MW) =
CALCULATE(AVERAGE(detection_horaire[puissance_MW]),
          detection_horaire[en_marche] = 1)
```

```
Disponibilite (%) = AVERAGE(detection_horaire[en_marche]) * 100
```

```
Rendement moyen (%) =
CALCULATE(AVERAGE(detection_horaire[rendement_pct]),
          detection_horaire[en_marche] = 1)
```

```
Heures anormales =
CALCULATE(COUNTROWS(detection_horaire),
          detection_horaire[anomalie] = TRUE())
```

```
Episodes d'alerte = COUNTROWS(anomalies_detectees)
```

Et la mesure qui permet d'afficher les anomalies en points rouges sur la
courbe (le même principe que les points rouges du dashboard Streamlit) :

```
Puissance si anomalie =
CALCULATE(MAX(detection_horaire[puissance_MW]),
          detection_horaire[anomalie] = TRUE())
```

(dupliquer cette mesure pour les autres variables si besoin :
vibrations, rendement, température...)

## 4. Page 1 : Vue d'ensemble

- En haut, 5 visuels "Carte" : Production (GWh), Puissance moyenne (MW),
  Disponibilite (%), Rendement moyen (%), Episodes d'alerte.
- Au centre, un "Graphique en courbes" :
  - Axe X : `date`
  - Axe Y : `puissance_MW` (moyenne) ET la mesure `Puissance si anomalie`
  - Dans Format > Lignes : pour la série "Puissance si anomalie", mettre
    la largeur de ligne à 0, activer les marqueurs, couleur rouge.
    Pour la série principale, marqueurs désactivés, couleur bleue.
  - Résultat : la courbe bleue avec les heures anormales en points rouges.
- À droite ou en bas, un "Segment" (slicer) sur `date` (style "Entre")
  et un segment sur `severite` de anomalies_detectees.
- Astuce démo : zoomer sur mars 2025 pour montrer la dérive des vibrations
  (changer la variable du graphique pour `vibrations_mm_s`).

## 5. Page 2 : Alertes et maintenance

- Un visuel "Table" sur anomalies_detectees avec les colonnes :
  date_debut, date_fin, duree_h, variables, methode, severite, diagnostic.
  - Mise en forme conditionnelle sur `severite` : haute en rouge,
    moyenne en orange, faible en gris (Format > Éléments de cellule >
    Couleur d'arrière-plan > Règles).
- Un "Graphique en barres" : nombre d'épisodes par `methode`
  (statistique, ML, statistique+ML), pour visualiser l'apport du ML.
- Un second tableau avec historique_maintenance (date, type, equipement,
  duree_h, description).

## 5 bis. Style maquette (bleu et blanc, logo TAQA)

Objectif : bande latérale bleue à gauche avec le logo et les 5 cartes KPI,
bandeau titre en haut, le reste en blanc.

1. Importer le thème : Affichage > Thèmes > flèche du menu > "Rechercher des
   thèmes" > sélectionner `dashboard/theme_taqa.json`.
2. Bande latérale : Insérer > Formes > Rectangle, couleur de remplissage
   #00437C, l'étirer sur toute la hauteur à gauche. S'il masque les visuels :
   clic droit > Organiser > Reculer jusqu'à l'arrière-plan (ou volet
   Sélection).
3. Logo : Insérer > Image > logo TAQA, le poser en haut de la bande.
4. Cartes KPI transparentes sur la bande : sélectionner une carte, volet
   Format > onglet Général > Effets > Arrière-plan > désactiver le bouton.
   (Dans le nouveau visuel Carte, désactiver Bordure/Diviseur/Arrière-plan
   dans l'onglet Objet visuel ne suffit pas : c'est bien le toggle de
   l'onglet Général qui enlève le fond blanc.)
5. Texte des cartes en blanc : onglet Objet visuel > taper "couleur" dans la
   recherche du volet > passer en blanc la couleur de la valeur d'appel et
   de l'étiquette.
6. Répliquer sur les 4 autres cartes avec le pinceau de mise en forme.
7. Bandeau titre : Insérer > Zone de texte "TABLEAU DE BORD : SUIVI DE
   PRODUCTION", en blanc gras sur un rectangle bleu #00437C en haut de page.
8. Vérifier les marqueurs anomalies du graphique : le thème peut les
   recolorer, remettre rouge #D64545 (Format > Lignes > Marqueurs, sur la
   série "Puissance si anomalie" uniquement).
9. Ajouter un Segment sur la date (style "Entre"), puis Ctrl+S.

## 5 ter. Pages 3 et 4 (approfondissement)

Mesures et colonne supplémentaires :

```
Vibrations si anomalie =
CALCULATE(MAX(detection_horaire[vibrations_mm_s]),
          detection_horaire[anomalie] = TRUE())
```

```
Rendement si anomalie =
CALCULATE(MAX(detection_horaire[rendement_pct]),
          detection_horaire[anomalie] = TRUE())
```

```
Duree moyenne episode (h) = AVERAGE(anomalies_detectees[duree_h])
```

Colonne (Modélisation > Nouvelle colonne, sur anomalies_detectees) :

```
Mois = FORMAT(anomalies_detectees[date_debut], "YYYY-MM")
```

Page 3 "Analyse des anomalies" (copier bandeau + logo depuis la page 2) :

- Histogramme empilé : axe X = Mois, valeur = Nombre de date_debut,
  légende = severite. Montre les vagues d'anomalies (juin 2025).
- Anneau : répartition des épisodes par severite.
- Barres horizontales : somme de duree_h par variables.
- Carte : mesure "Duree moyenne episode (h)".

Page 4 "Zoom technique" :

- Graphique en courbes : axe X = date, Y = moyenne de vibrations_mm_s
  + mesure "Vibrations si anomalie" (ligne largeur 0, marqueurs rouges).
  Ajouter la ligne de seuil ISO : icône loupe/analytique du volet
  Visualisations > Ligne constante Y = 4,5, couleur rouge, pointillés.
  Zoomer sur mars 2025 avec un segment de dates : la dérive sort du bruit
  plusieurs jours avant l'arrêt forcé, c'est la diapo clé de la soutenance.
- Second graphique en courbes : rendement_pct (moyenne) + mesure
  "Rendement si anomalie" en marqueurs rouges. Les deux encrassements
  (juin 2025, avril 2026) et leur retour brutal a la normale.

## 6. Relations entre tables (facultatif)

Les trois tables peuvent vivre sans relation (les segments de date
s'appliquent alors par table). Pour un filtrage croisé propre, créer une
table de dates (Modélisation > Nouvelle table) :

```
Calendrier = CALENDAR(DATE(2025,1,1), DATE(2026,6,30))
```

puis la relier à detection_horaire[date] (1 vers plusieurs) et à
anomalies_detectees[date_debut], et utiliser Calendrier[Date] dans les
segments et les axes.

## 7. Actualisation

Le rapport pointe vers les CSV du dossier data. Après chaque exécution du
pipeline (`python scripts/04_pipeline.py`), il suffit de cliquer sur
Accueil > Actualiser dans Power BI pour recharger les nouveaux résultats.
C'est l'argument à donner en soutenance : le pipeline produit des CSV,
et n'importe quel outil de restitution (Streamlit ou Power BI) les consomme.
