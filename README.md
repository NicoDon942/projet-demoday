# Pollution & Météo : quand le temps qu'il fait décide de l'air qu'on respire

Projet de fin d'études de la formation Jedha Data Fullstack : Construire un pipeline de données alimentant un dashboard<br>

## Problématique
Observation de la qualité de l'air sur l'espace franco-suisse :<br> 
Quels sont les effets de la météo sur la pollution de l'air dans les grandes villes ?<br>

Pipeline de données automatisé (2013 → aujourd'hui, ~440 stations, 75 villes) qui croise chaque jour la pollution de l'air (NO₂, O₃) et la météo, alimente un dashboard Power BI et une API de prédiction.

<p align="center">
  <img src="docs/images/illustration_poumons_o3_no2.png" alt="Illustration : une personne respire des molécules d'ozone (O₃) et de dioxyde d'azote (NO₂), qui atteignent ses poumons" width="200">
</p>

## Collaborateurs
Narimane Chettouh<br>
Nicolas Donnier<br>
Pacôme Blanco<br>
Sébastien Vatinel<br>

### Mon rôle (Nicolas Donnier)
Conception et mise en œuvre du pipeline de données : extraction de la météo (Google Earth Engine) et de la pollution (API EEA), stockage brut dans Amazon S3, nettoyage, contrôles et chargement dans PostgreSQL (Neon), automatisation quotidienne (GitHub Actions, Google Cloud Scheduler), modèle de données et documentation technique.

## Architecture

<p align="center">
  <a href="docs/images/architecture.png">
    <img src="docs/images/architecture.png" alt="Architecture du pipeline : sources EEA, Earth Engine et Zenodo, extraction Python vers Amazon S3, nettoyage et chargement dans PostgreSQL (Neon), puis Power BI, modèle XGBoost et API FastAPI ; déclenchement quotidien par Google Cloud Scheduler et GitHub Actions" width="100%">
  </a>
</p>

| Étape | Outils |
|---|---|
| Extraction | Python, API EEA, Google Earth Engine (ERA5) |
| Stockage brut (bronze) | Amazon S3 |
| Base nettoyée (silver) | PostgreSQL (Neon) |
| Automatisation | Google Cloud Scheduler → GitHub Actions (chaque jour à 6 h 17) |
| Analyse et restitution (gold) | Power BI, XGBoost, FastAPI (déployée sur Render) |

## Sources de données
- Données sur la qualité de l'air (NO₂, O₃) :
    [Agence Européenne de l'Environnement](https://eeadmz1-downloads-webapp.azurewebsites.net/)
- Données météorologiques :
    [Réanalyse météorologique ERA5 (Copernicus)](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=overview), récupérées via [Google Earth Engine](https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_HOURLY)
- Métadonnées des stations de mesure :
    [Zenodo – EEA Air Quality In-Situ Measurement Station Data](https://zenodo.org/records/17085064)

NB : toutes les sources de données utilisées pour ce projet sont sous licence CC BY 4.0.

Contient des informations modifiées du Copernicus Climate Change Service (2026).


## Pollution et santé publique 
Recommandations pour les seuils de vigilance par l'OMS (WHO 2021 global air quality guidelines) : 
- [Ozone O₃](https://www.eea.europa.eu/en/analysis/publications/air-quality-status-report-2026/ozone-o3) : 100 µg/m³ (maximum journalier de la moyenne glissante sur 8 h)
- [Dioxyde d'azote NO₂](https://www.eea.europa.eu/en/analysis/publications/air-quality-status-report-2026/nitrogen-dioxide-no2) : 25 µg/m³ (moyenne sur 24 h)


## Dashboard Power BI
<p align="center">
  <a href="docs/images/dashboard_pollution_meteo.png">
    <img src="docs/images/dashboard_pollution_meteo.png" alt="Page « Pollution et météo » du dashboard Power BI : concentrations d'O₃ et de NO₂ en fonction d'une variable météo, par saison, avec les seuils de l'OMS" width="100%">
  </a>
</p>

## Résultats clés
- **Ozone (O₃) : la météo décide.** La météo du jour explique à elle seule environ 74 % des variations ; le modèle complet atteint 86 % (erreur moyenne de 7,7 µg/m³ sur le maximum journalier sur 8 h).
- **Dioxyde d'azote (NO₂) : l'activité humaine décide.** La météo seule n'explique presque rien ; avec la pollution de la veille, le modèle atteint 81 % (erreur moyenne de 3,5 µg/m³).
- **Confinement (avril 2020) :** malgré une météo défavorable, le NO₂ a baissé de 43 % par rapport à la moyenne d'avril 2017–2019 (−45 % en France avec le confinement strict, −26 % en Suisse avec le semi-confinement), signe du poids du trafic.

*Scores mesurés sur l'année 2025, que le modèle n'avait jamais vue à l'entraînement (XGBoost, entraîné sur 2013–2024).*


## API de prédiction
L'API est en ligne : [air-meteo-api.onrender.com/docs](https://air-meteo-api.onrender.com/docs). Le premier appel peut prendre une minute, le temps que le service sorte de veille.


## Documentation
- [Extraction des données](docs/extraction.md) : sources, mode d'emploi des scripts, limites connues
- [Dictionnaire de données ERA5](docs/dictionnaire_donnees_era5.md)
- [Dictionnaire de données EEA](docs/dictionnaire_donnees_eea.md)
- [Traitement de la pollution](docs/filtre_pollution.md) : nettoyage des mesures EEA, moyennes journalières, maximum sur 8 h de l'O3 et chargement dans la base
- [Chargement de la météo](docs/chargement_meteo.md) : nettoyage, contrôles et chargement dans la base
- [Table des stations](docs/stations.md) : rattachement des stations aux villes de la météo
- [Schéma de la base de données](docs/schema_bdd.md) : tables, liens et reconstruction de la base
- [Structure SQL de la base](sql/schema.sql) : création des 4 tables (clés et contrôles)
- [API de prédiction de la pollution](docs/readme_api.md) : utilisation des modèles entraînés via FastAPI
- [Extraction quotidienne automatique](docs/automatisation.md) : déclenchement par Google Cloud Scheduler, workflow GitHub Actions, accès et limites

