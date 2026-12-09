# Extraction quotidienne automatique (Cloud Scheduler + GitHub Actions)

Chaque jour à 6 h 17 (heure de Genève), Google Cloud Scheduler lance le workflow GitHub qui extrait les nouvelles données et les charge dans la base Neon. Le workflow est décrit dans `.github/workflows/extraction_quotidienne.yml`.

## Fonctionnement

```mermaid
flowchart LR
    subgraph pollution["Tâche Pollution (EEA)"]
        A1["extract_eea.py&nbsp;&nbsp;<br/>EEA → S3"] --> A2["filtre_pollution.py&nbsp;&nbsp;<br/>(mode quotidien)&nbsp;&nbsp;<br/>S3 → Neon"]
    end
    subgraph meteo["Tâche Météo (ERA5)"]
        B1["extract_meteo.py&nbsp;&nbsp;<br/>Earth Engine → S3&nbsp;&nbsp;"] --> B2["load_meteo.py&nbsp;&nbsp;<br/>S3 → Neon"]
    end
```

- **Quand** : chaque jour à 6 h 17, heure de Genève (heure d'été comprise), déclenché par Google Cloud Scheduler. Le cron intégré à GitHub a été abandonné : ses lancements étaient retardés de plusieurs heures, voire sautés (aucun lancement le 09.12.2026).
- **Deux tâches indépendantes**, lancées en parallèle : si l'une échoue, l'autre continue.
- **En cas d'échec d'une extraction** (fichier ou mois impossible à récupérer après 3 tentatives),
  le script se termine en erreur : GitHub arrête la tâche **avant** le chargement, et la base
  garde les données de la veille. Le lancement suivant retente automatiquement.
- **Durée** (premier lancement, 02.12.2026) : environ 20 minutes pour la pollution,
  5 minutes pour la météo.

| Tâche | Ce qui est mis à jour chaque jour |
|---|---|
| Pollution | Les 711 fichiers non vérifiés (E2a) sont retéléchargés, puis les **7 derniers jours** de `mesures_journalieres` sont remplacés |
| Météo | Le mois en cours (et un mois terminé resté incomplet) est réextrait, puis `meteo_journaliere` est entièrement rechargée |

Les données sont à jour jusqu'à la veille pour la pollution, et avec environ une semaine de décalage pour la météo (délai de publication d'ERA5, plus le dernier jour incomplet, écarté).

## Lancer le workflow à la main

Onglet **Actions** du dépôt → **Extraction quotidienne** → **Run workflow**.
Le journal de chaque étape s'affiche en direct en cliquant sur la tâche.

## Déclenchement quotidien (Google Cloud Scheduler)

Une tâche Cloud Scheduler appelle chaque matin l'API GitHub pour lancer le workflow, comme le bouton « Run workflow ».

| Réglage | Valeur |
|---|---|
| Projet Google Cloud | `air-meteo-515813` |
| Tâche | `extraction-quotidienne-air-meteo` (région `europe-west6`, Zurich) |
| Fréquence | `17 6 * * *`, fuseau `Europe/Zurich` |
| Appel | `POST https://api.github.com/repos/NicoDon942/projet-demoday/actions/workflows/extraction_quotidienne.yml/dispatches`, corps `{"ref":"main"}` |
| Authentification | Jeton GitHub à accès limité `cloud-scheduler-air-meteo` : ce seul dépôt, permission « Actions : lecture et écriture », expiration le 10.06.2027 |
| Nouvelles tentatives | 2, si l'appel échoue |

Pour tester : console Google Cloud → Cloud Scheduler → menu de la tâche → **Forcer l'exécution**.

Coût : Cloud Scheduler offre 3 tâches gratuites par mois et par compte de facturation ; un budget avec alertes par e-mail (5 CHF par mois) surveille le compte.

## Accès utilisés (secrets GitHub)

Les accès sont enregistrés dans les secrets du dépôt
(**Settings → Secrets and variables → Actions**) et remplacent le fichier `.env`.
Leurs valeurs ne sont jamais visibles, ni dans GitHub ni dans les journaux.

| Secret | Contenu |
|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Clé de l'utilisateur AWS `github-actions-projet` (groupe `projet-air-meteo` : lecture et écriture dans le bucket, sans suppression) |
| `AWS_DEFAULT_REGION`, `S3_BUCKET` | `eu-west-3`, `air-meteo-jedha-nd` |
| `DATABASE_URL` | Adresse de la base Neon |
| `GEE_PROJECT` | Projet Google Cloud `air-meteo-515813` |
| `GEE_SERVICE_ACCOUNT_KEY` | Clé JSON du compte de service `github-actions-meteo` (rôles : lecteur de ressources Earth Engine, consommateur Service Usage) |

En local, `GEE_SERVICE_ACCOUNT_KEY` reste vide : les scripts utilisent
l'authentification `ee.Authenticate` faite une fois sur la machine
(voir `connecter_earth_engine()` dans `src/extract_meteo.py`).

## Ce qui n'est pas automatisé

- **Les métadonnées des stations** (`extract_metadata.py`) et la table `stations`
  (`maj_stations.py`) : la version du fichier Zenodo est figée, les relancer chaque jour
  ne changerait rien. Les mesures d'un nouveau capteur sont chargées malgré tout
  (pas de clé étrangère entre mesures et stations), mais ne sont rattachées à aucune ville.
- Pour passer à une nouvelle version Zenodo : changer `ZENODO_RECORD` dans
  `extract_metadata.py`, puis lancer `extract_metadata.py` et `maj_stations.py`.
  **Attention** : `extract_metadata.py` ne fait rien si le fichier existe déjà dans S3
  (même nom pour toutes les versions) ; il faut donc d'abord supprimer l'ancien fichier de S3.

## Limites connues

- **Extraction EEA séquentielle** : les 711 fichiers E2a sont téléchargés un par un
  (environ 15 minutes pour 114 Mo). Des téléchargements en parallèle réduiraient
  fortement cette durée.
- **Branche** : Cloud Scheduler lance toujours la branche `main` (indiquée dans le corps de l'appel).
- **Expiration du jeton GitHub** (10.06.2027) : il faudra le renouveler et le remplacer dans la tâche Cloud Scheduler ; sinon, l'appel échouera (code 401), visible dans la colonne « État de la dernière exécution ». Aucune alerte n'est encore envoyée en cas d'échec.
- **Python 3.10** : la bibliothèque Google affiche un avertissement (fin des mises à jour
  pour Python 3.10). Sans effet aujourd'hui ; passer à Python 3.11 le ferait disparaître.
- **Adresses de téléchargement EEA** : le script télécharge les adresses renvoyées par l'API de l'EEA
  sans vérifier le serveur. Risque faible (API officielle, en https) ; une liste de serveurs
  autorisés serait une amélioration possible.

## Après le projet

Révoquer les accès créés pour l'automatisation :
- Google Cloud : supprimer la tâche Cloud Scheduler (une tâche en pause continue de compter), puis la clé (ou le compte de service `github-actions-meteo`) ;
- GitHub : supprimer le jeton `cloud-scheduler-air-meteo` (Settings → Developer settings → Personal access tokens), puis les 7 secrets, ou désactiver le workflow ;
- AWS : désactiver puis supprimer la clé de l'utilisateur `github-actions-projet` ;
- Neon : changer le mot de passe de la base.