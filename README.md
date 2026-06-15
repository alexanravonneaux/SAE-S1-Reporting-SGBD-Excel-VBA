# 📊 SAE S1 — Reporting automatisé depuis un SGBD (Excel, VBA)

![Formation](https://img.shields.io/badge/BUT-Science%20des%20données-blue)
![Semestre](https://img.shields.io/badge/Semestre-1-green)
![Excel](https://img.shields.io/badge/Excel-VBA-217346?logo=microsoftexcel&logoColor=white)

**Auteur** : Alexan RAVONNEAUX | **IUT de Niort** – Université de Poitiers | **S1 (2024-2025)**

---

## 📋 Description

Création de rapports automatisés à partir d'une base de données relationnelle. Ce projet connecte Excel à un SGBD (Access/SQL Server), extrait les données via des requêtes SQL, puis génère automatiquement des rapports mis en forme grâce à des macros VBA.

## 🎯 Objectifs pédagogiques
- Connecter Excel à un SGBD relationnel via ODBC
- Écrire des requêtes SQL d'extraction de données
- Automatiser la mise en forme et la génération de rapports avec VBA
- Produire des tableaux et graphiques dynamiques

## 🔧 Technologies

| Outil | Rôle |
|-------|------|
| Microsoft Excel | Interface et mise en forme des rapports |
| VBA (Visual Basic for Applications) | Automatisation et macros |
| SQL | Requêtes d'extraction de données |
| Access / SGBD | Stockage des données sources |

## 📂 Structure du projet

`
SAE1_Reporting_SGBD_Excel_VBA/
├── README.md
├── rapport_final.xlsm     # Classeur Excel avec macros VBA
├── scripts_sql/           # Requêtes SQL d'extraction
└── documentation/         # Rapport et explications
`

## 🚀 Utilisation

1. Ouvrir apport_final.xlsm dans Excel (activer les macros)
2. Configurer la connexion ODBC vers le SGBD source
3. Exécuter la macro principale pour générer le rapport

## 📊 Résultats
- Rapport automatisé généré en 1 clic depuis la base de données
- Tableaux croisés dynamiques mis à jour automatiquement
- Graphiques de synthèse générés par VBA
