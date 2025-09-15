# PWGLPI

Automatisation du traitement des exports GLPI et génération automatique de dashboards Power BI.

## Présentation
Ce projet surveille un dossier pour détecter l’arrivée de nouveaux fichiers CSV exportés depuis GLPI, les nettoie automatiquement, puis lance Power BI Desktop pour visualiser les données. Toutes les étapes sont consignées dans un fichier de logs.

## Prérequis
- Python 3.8+
- Power BI Desktop (installé sur la machine)
- Git

## Installation
1. Clonez le projet :
   ```sh
   git clone https://github.com/Soulimane-hub/PWGLPI2.git
   cd PWGLPI2
   ```
2. Installez les dépendances Python :
   ```sh
   python -m venv .venv
   .venv\Scripts\activate  # Sous Windows
   pip install -r requirements.txt
   ```
3. Configurez les chemins dans `glpi_watcher.py` si nécessaire (par défaut, tout est prêt pour un usage local).

## Utilisation
- Placez vos fichiers CSV exportés de GLPI dans le dossier `raw/`.
- Lancez le script principal :
   ```sh
   python scripts/glpi_watcher.py
   ```
- Le fichier nettoyé apparaîtra dans `processed/cleaned_latest.csv` et Power BI s’ouvrira automatiquement.

## Structure du projet
```
PWGLPI/
├── dashboard/
├── processed/
├── raw/
├── scripts/
│   ├── glpi_api_adapter.py
│   ├── glpi_watcher.py
│   └── Run_GLPI_Auto.bat
├── logs.txt
├── requirements.txt
└── README.md
```

## Générer un diagramme avec GitDiagram
Ajoutez ce bloc dans votre README pour visualiser l’architecture avec GitDiagram (remplacez le contenu si besoin) :

```gitdiagram
root
  ├─ dashboard
  ├─ processed
  ├─ raw
  ├─ scripts
  │    ├─ glpi_api_adapter.py
  │    ├─ glpi_watcher.py
  │    └─ Run_GLPI_Auto.bat
  ├─ logs.txt
  ├─ requirements.txt
  └─ README.md
```

Vous pouvez adapter ce schéma selon l’évolution de votre projet.

---

Pour toute question ou amélioration, ouvrez une issue sur le dépôt GitHub.
