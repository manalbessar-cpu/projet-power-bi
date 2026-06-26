# 📊 Analyse des Données Éducatives avec Power BI

## 📌 Description

Ce projet consiste à concevoir un tableau de bord décisionnel interactif avec **Power BI** à partir de trois jeux de données représentant un établissement scolaire fictif.

L'objectif est d'analyser les performances des élèves, la charge de travail des enseignants ainsi que les résultats des cours afin d'aider la direction à prendre des décisions basées sur les données.

---

## 🎯 Objectifs

* Nettoyer et préparer les données avec **Power Query**.
* Modéliser les relations entre les différentes tables.
* Créer des mesures avancées en **DAX**.
* Concevoir des tableaux de bord interactifs.
* Identifier les tendances et proposer des recommandations.

---

## 📁 Jeux de données

Le projet utilise trois fichiers CSV :

### 👨‍🎓 students.csv

Informations sur les élèves :

* Student ID
* Nom complet
* Date de naissance
* Genre
* Date d'inscription
* Niveau scolaire
* Section
* Statut
* Moyenne générale
* Nombre d'absences
* Teacher ID

### 👨‍🏫 teachers.csv

Informations sur les enseignants :

* Teacher ID
* Nom complet
* Date d'embauche
* Matière
* Département
* Niveau enseigné
* Type de contrat
* Heures hebdomadaires
* Ville
* Note d'évaluation

### 📚 courses.csv

Informations sur les cours :

* Course ID
* Nom du cours
* Teacher ID
* Student ID
* Semestre
* Année scolaire
* Heures prévues
* Heures réalisées
* Note obtenue
* Résultat (Réussi / Échoué)

---

# 🧹 Préparation des données

Les traitements réalisés dans **Power Query** :

* Gestion des valeurs manquantes.
* Suppression des doublons.
* Correction des types de données.
* Standardisation des textes.
* Uniformisation des dates.
* Correction des valeurs incohérentes.

### Colonnes calculées

* Âge de l'élève
* Ancienneté de l'enseignant
* Taux de réalisation des cours
* Année d'inscription

---

# 🗂️ Modélisation

Relations créées :

* Students → Teachers
* Courses → Students
* Courses → Teachers

Création d'une table calendrier (**DimDate**) avec :

* Année
* Mois
* Trimestre
* Semaine

---

# 📈 Mesures DAX

Les principales mesures créées :

* Total Élèves
* Moyenne Générale
* Taux de Réussite
* Élèves à Risque
* Heures Moyennes par Enseignant
* Top Matières
* Évolution des Inscriptions

---

# 📊 Dashboards

## 🏫 Page 1 — Vue Élèves

### KPIs

* Total Élèves
* Moyenne Générale
* Taux de Réussite
* Élèves à Risque

### Visualisations

* Répartition par niveau scolaire
* Évolution des inscriptions
* Corrélation Absences / Moyenne
* Répartition par statut

---

## 👨‍🏫 Page 2 — Vue Enseignants

### KPIs

* Total Enseignants
* Ancienneté moyenne
* Heures hebdomadaires moyennes
* Note moyenne d'évaluation

### Visualisations

* Répartition par matière
* Répartition par type de contrat
* Distribution des évaluations
* Top 5 & Flop 5 enseignants

---

## 📚 Page 3 — Vue Cours & Résultats

### KPIs

* Total Cours
* Taux moyen de réalisation
* Taux de réussite par semestre

### Visualisations

* Réussite / Échec par matière
* Évolution des notes
* Tableau des matières (moyenne ≥ 12)

---

# 🎛️ Interactivité

Le rapport comprend :

* Slicer Année scolaire
* Slicer Niveau scolaire
* Slicer Matière
* Slicer Type de contrat
* Slicer Semestre
* Bouton de réinitialisation des filtres

---

# 💡 Principaux Insights

* Identification des matières présentant le plus fort taux d'échec.
* Détection des enseignants sous-chargés ou surchargés.
* Analyse des élèves à risque à partir des absences et des notes.
* Recommandations pour améliorer la réussite scolaire.

---

# 🛠️ Technologies utilisées

* Power BI
* Power Query
* DAX
* CSV

---

# 📂 Structure du projet

```
📦 Analyse-Donnees-Educatives-PowerBI
│
├── Data/
│   ├── students.csv
│   ├── teachers.csv
│   └── courses.csv
│
├── PowerBI/
│   └── Analyse_Educative.pbix
│
├── Presentation/
│   └── Presentation_Projet.pptx
│
├── Images/
│   ├── Dashboard_Accueil.png
│   ├── Dashboard_Eleves.png
│   ├── Dashboard_Enseignants.png
│   └── Dashboard_Cours.png
│
└── README.md
```

---

# 👩‍💻 Réalisé par

**Manal Bessar**

Formation : **Data Analyst**

Promotion : **2026**
