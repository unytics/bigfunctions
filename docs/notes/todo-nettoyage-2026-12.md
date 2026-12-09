---
title: To-do de nettoyage (décembre 2026)
search:
  exclude: true
robots: noindex, nofollow
---

# BigFunctions : to-do de nettoyage

*Décembre 2026. Note interne, non indexée. Elle accompagne l'[analyse stratégique](analyse-strategique-2026-12.md) : nettoyer le catalogue (170 fonctions), remettre le dépôt en état et améliorer ce qui se voit du site, sans relancer le projet. Les équivalents natifs cités sont ceux de la documentation de BigQuery à cette date ; ceux marqués « à vérifier » doivent être testés avant d'écrire la page de remplacement.*

---

## 0. Les règles du nettoyage

1. **Mesurer avant de retirer.** Une fonction publique est appelée depuis les requêtes d'autres projets : la retirer casse leurs requêtes. On décide fonction par fonction avec les chiffres d'usage (§1).
2. **Retirer en trois temps**, jamais d'un coup :
    - **Déprécier** : la page dit « dépréciée », donne l'équivalent natif en SQL à copier, et la fonction marche encore ;
    - **Couper** (après 2 à 3 mois) : la fonction renvoie une erreur claire, `ERROR('send_x est retirée : utilisez AI.GENERATE, voir https://unytics.io/bigfunctions/...')` ;
    - **Supprimer** des datasets publics. **La page reste**, réécrite en « Comment faire X nativement dans BigQuery » : elle garde son trafic Google et devient honnête.
3. **Priorité aux fonctions Python (remote).** Elles tournent sur le Cloud Run d'Unytics : elles coûtent, elles cassent quand une API change, et elles font sortir les données du projet de l'appelant. Les fonctions SQL et JS tournent dans BigQuery, chez l'appelant, et ne coûtent rien à Unytics : les garder ne pose pas de problème, il suffit d'ajouter l'équivalent natif sur leur page.
4. **Une fonction cassée est retirée ou réparée dans la semaine.** C'est ce qui fait le plus de tort au projet.

---

## 1. Étape 0 : mesurer (1 jour)

- [ ] **Appels par fonction et par projet appelant**, sur 90 jours : journaux Cloud Run du projet `bigfunctions` pour les fonctions Python ; `INFORMATION_SCHEMA.JOBS` ne voit que les jobs du projet lui-même, donc pour les fonctions SQL et JS l'usage n'est pas mesurable directement (à noter dans la décision).
- [ ] **Coût mensuel** par service : Cloud Run, SendGrid, API Google Maps, Vertex AI, ipinfo, Apify.
- [ ] **Trafic des pages** dans Plausible (déjà installé sur le site) : les 30 pages les plus vues, les recherches d'entrée.
- [ ] **Google Search Console** pour `unytics.io` : vérifier que le site y est, relever les requêtes qui amènent sur `/bigfunctions/`.
- [ ] Ranger le résultat dans un tableau (fonction, appels 90 j, projets distincts, coût, vues de la page) : c'est lui qui tranche les cas « à décider » ci-dessous.

---

## 2. Fonctions à retirer : BigQuery le fait nativement

### 2.1 IA générative (toutes en Python, sur l'infrastructure d'Unytics)

| Fonction | Équivalent natif | Action |
|---|---|---|
| `ask_ai` | `AI.GENERATE` | [ ] Retirer |
| `categorize` | `AI.CLASSIFY` (catégories données), `AI.GENERATE` avec un schéma de sortie | [ ] Retirer (utilise un modèle Gemini 1.5 retiré) |
| `generate_categories` | `AI.GENERATE_TABLE` / `AI.AGG` (à vérifier) | [ ] Retirer (Gemini 1.5 retiré) |
| `sentiment_score` | `AI.SCORE`, ou `ML.UNDERSTAND_TEXT` (à vérifier) | [ ] Retirer |
| `translate` | `ML.TRANSLATE` (à vérifier), ou `AI.GENERATE` | [ ] Retirer |
| `generate_sql` | Gemini dans BigQuery (génération de SQL dans l'éditeur) et assistants connectés | [ ] Retirer |
| `ask_my_data` | Gemini dans BigQuery, analyses conversationnelles, assistants connectés à BigQuery | [ ] Retirer |
| `ask_appstore_reviews` | `AI.GENERATE` sur les avis de `get_appstore_reviews` | [ ] Retirer (la page peut montrer la combinaison native) |
| `get_webpage_data` | `get` (ou `get_webpage_metadata`) puis `AI.GENERATE` | [ ] Retirer : cassée (Gemini 1.5, ticket #201) |
| `generate_face_embedding` | `ML.GENERATE_EMBEDDING` multimodal (à vérifier) | [ ] Retirer : donnée biométrique envoyée à un tiers, ne devrait pas exister en public |
| `detect_language` (JS) | `AI.GENERATE`, `ML.UNDERSTAND_TEXT` (à vérifier) | [ ] Garder (gratuit, JS) mais citer l'alternative |

### 2.2 Données sensibles

| Fonction | Équivalent natif | Action |
|---|---|---|
| `deidentify` | Sensitive Data Protection (désidentification, intégration BigQuery) | [ ] Retirer : envoyer des données personnelles au Cloud Run d'un tiers pour les masquer est un contresens |
| `detect_sensitive_info` | Sensitive Data Protection (profilage natif des tables BigQuery) | [ ] Retirer, même raison |

### 2.3 Machine learning et statistiques

| Fonction | Équivalent natif | Action |
|---|---|---|
| `prophet`, `prophet_table` | `AI.FORECAST` (TimesFM), `ML.FORECAST` avec `ARIMA_PLUS` | [ ] Retirer (Python, lourd) |
| `z_scores` | `ML.STANDARD_SCALER` | [ ] Déprécier, garder la page |
| `min_max_scaler` | `ML.MIN_MAX_SCALER` | [ ] Déprécier, garder la page |
| `quantize_into_bins`, `quantize_into_bins_with_labels` | `ML.BUCKETIZE`, `RANGE_BUCKET` | [ ] Déprécier, garder la page |
| `quantize_into_fixed_width_bins` | `RANGE_BUCKET` sur un `GENERATE_ARRAY` | [ ] Déprécier, garder la page |
| `compute_linear_regression_coefficients` | `COVAR_POP(x, y) / VAR_POP(x)` pour la pente ; `LINEAR_REG` de BigQuery ML | [ ] Déprécier, garder la page |

### 2.4 Dates, tableaux, JSON, métadonnées

| Fonction | Équivalent natif | Action |
|---|---|---|
| `timestamp_from_unix_date_time` | `TIMESTAMP_SECONDS`, `TIMESTAMP_MILLIS`, `TIMESTAMP_MICROS` | [ ] Déprécier |
| `timestamp_to_unix_date_time` | `UNIX_SECONDS`, `UNIX_MILLIS`, `UNIX_MICROS` | [ ] Déprécier |
| `generate_dates` | `GENERATE_DATE_ARRAY` | [ ] Déprécier |
| `last_value` | `ARRAY_LAST` | [ ] Déprécier |
| `json_keys` | `JSON_KEYS` | [ ] Déprécier |
| `get_table_columns` | `INFORMATION_SCHEMA.COLUMNS` | [ ] Déprécier |
| `list_dataset_tables` | `INFORMATION_SCHEMA.TABLES` | [ ] Déprécier |
| `get_latest_partition_timestamp` | `INFORMATION_SCHEMA.PARTITIONS` | [ ] Déprécier (ticket #86 ouvert depuis 2023) |
| `upsert` | `MERGE` | [ ] Garder la page comme recette `MERGE`, déprécier la procédure |
| `deduplicate_rows` | `QUALIFY ROW_NUMBER() OVER (...) = 1` | [ ] Idem |

### 2.5 Exécution de code et utilitaires sans objet

| Fonction | Raison | Action |
|---|---|---|
| `run_python` | Exécute du code arbitraire sur l'infrastructure d'Unytics ; les UDF Python natives le font chez l'appelant, avec paquets PyPI | [ ] Retirer en priorité (risque de sécurité et de coût) |
| `sleep` | Occupe un Cloud Run pour attendre | [ ] Retirer |
| `list_public_datasets` | La console et Analytics Hub le font | [ ] Retirer si l'usage est nul |

### 2.6 Remplacées par BI Components

| Fonction | Action |
|---|---|
| `chart` (Chart.js), `sankey_chart` (Google Charts) | [ ] Déprécier ; la page renvoie vers BI Components pour les graphiques, et vers l'axe « rapport planifié » de l'analyse stratégique |
| `explore_table`, `explore_column`, `explore_dataset` | [ ] À décider avec l'usage : Gemini dans BigQuery (*data insights*) et les profils de données Dataplex font une partie du travail. Procédures SQL, sans coût pour Unytics : peuvent rester |

---

## 3. Fonctions à vérifier une par une (elles dépendent d'un service externe)

Pour chacune : l'appeler avec l'exemple de sa page, corriger ou retirer, noter la date du test.

- [ ] `send_teams_message`, `send_teams_adaptive_card` : Microsoft a retiré les connecteurs Office 365 / webhooks entrants de Teams au profit de Workflows. Probablement cassées ; à migrer vers les URL de Workflows ou à retirer.
- [ ] `geocode_fr` : l'API Adresse de data.gouv.fr a migré vers la Géoplateforme de l'IGN (à vérifier).
- [ ] `get_google_trends`, `load_google_trends` : reposent sur une API non officielle, souvent bloquée. Le dataset public `bigquery-public-data.google_trends` couvre les recherches les plus fréquentes.
- [ ] `get_appstore_reviews`, `get_playstore_reviews` : du scraping, fragile.
- [ ] `load_saas_data`, `load_saas_data_into_temp_dataset` : connecteurs Airbyte en Python (projet Airbyte Serverless lui aussi en sommeil). Vérifier, sinon retirer et renvoyer vers dlt.
- [ ] `load_pinterest_report`, `load_pinterest_report_into_temp_dataset` : API Pinterest, version à vérifier.
- [ ] `exchange_rate`, `get_meteo` : API externes, vérifier la source et ses conditions d'usage.
- [ ] `get_data_from_apify` : vérifier l'API et le coût.
- [ ] `send_sms` : fournisseur et coût.
- [ ] `refresh_tableau`, `refresh_powerbi` : versions d'API.
- [ ] `ip2asn`, `ip2country`, `ip2country_name`, `ip2continent`, `ip2continent_name` : base `maxminddb` et jeton ipinfo, date de mise à jour de la base.
- [ ] `geocode`, `reverse_geocode`, `validate_address` : clé Google Maps payée par Unytics ; garder seulement avec la clé de l'appelant (le mécanisme de secrets existe).
- [ ] `html2pdf` : image Playwright, taille et temps de démarrage.
- [ ] `export_to_datastore`, `export_table_to_datastore` : Datastore est devenu Firestore en mode Datastore ; vérifier.
- [ ] `list_scheduled_queries` : API Data Transfer.

---

## 4. Ce qui reste, et qu'il faut garder propre

Ces fonctions sont le cœur utile du catalogue : des **actions** et des **formats** que BigQuery ne fait pas seul.

- **Actions** : `send_mail`, `send_mail_with_excel`, `send_mail_with_gmail`, `send_mail_with_sendgrid`, `send_slack_message`, `send_google_chat_message`, `post`, `get`, `get_json`, `upload_to_gsheet`, `upload_table_to_gsheet`, `export_to_pubsub`, `export_to_storage`, `trigger_dataform`, `refresh_*`.
- **Chargement** : `load_file`, `load_file_into_temp_dataset`, `load_duckdb_database`, `load_duckdb_database_into_temp_dataset`, `get_webpage_metadata`, `get_webpage_structured_data`.
- **Formats et conversions** : `json2excel`, `html2pdf`, `markdown2html`, `json2xml`, `xml2json`, `xml_extract`, `render_template`, `render_handlebars_template`.
- **JSON** : `json_query`, `json_schema`, `json_column_schema`, `json_items`, `json_values`, `json_merge`, `items2json`, `sql_to_flatten_json_column`, `create_materialized_view_w_flattened_json_column`.
- **Données utiles** : `faker`, `is_public_holiday`, `translated_month_name`, `translated_weekday_name`, `get_transport_emissions`, `gregorian2hijri`, `parse_date`, `date_sub_isoyear`.
- **Spécialisées** : `create_ga4_views` (GA4, bon potentiel de trafic), `h3`, `parse_user_agent`, `phone_number_info`, `is_phone_number_valid`, `connected_components`, `roc_auc`, `roc_curve`, `precision_recall_auc`, `precision_recall_curve`, `nps`, `benford_distance`, `ngram_frequency_similarity`, `frequent_values`, `rare_values`.
- **Une ligne de SQL, gardées pour leur page** : `array_contains`, `are_arrays_equal`, `array_intersect`, `array_union`, `max_value`, `min_value`, `sum_values`, `median_value`, `percentile_value`, `sort_values`, `sort_values_desc`, `distinct_values`, `remove_value`, `find_value`, `find_greater_value`, `find_lower_value`, `get_value`, `weighted_average`, `format_percentage`, `format_readable_quantity`, `format_readable_size`, `is_email_valid`, `camel2snake`, `remove_accents`, `remove_extra_whitespaces`, `remove_strings`, `remove_words`, `replace_special_characters`, `convert_non_ascii_characters_to_unicode_escape_sequences`, `url_decode`, `parse_url`.

Pour toutes :

- [ ] **Ajouter sur chaque page la version native en SQL** quand elle tient en quelques lignes (`(SELECT MAX(x) FROM UNNEST(arr))`, `NET.HOST(url)`, `NORMALIZE(...)`...). C'est utile au lecteur et c'est ce que Google et les assistants mettent en avant.
- [ ] **Avertir sur les données** en tête de chaque fonction Python publique : « vos lignes sont envoyées au service d'Unytics ; pour les données sensibles, déployez la fonction dans votre projet ».

---

## 5. Les fonctions internes, en chantier, ou orphelines

- [ ] `_export_table_to_unytics`, `export_table_to_unytics`, `create_temp_dataset` : internes à Unytics, publiques par accident ? Elles créent des datasets dans le projet `bigfunctions`. Les sortir des datasets publics.
- [ ] Les fonctions `*_into_temp_dataset` écrivent les données de l'appelant dans le projet `bigfunctions` : vérifier la durée de vie et la suppression de ces datasets, et le dire sur les pages.
- [ ] Le dossier `wip/` (`explore_events`, `explore_funnels`, `generate_website`, `list_bigquery_resources_in_current_project`) : finir ou supprimer. `generate_website` a des quotas, donc semble déployée : vérifier.
- [ ] Six pages de `use_cases/` sans fonction (`classify_text`, `detect_anomalies`, `gap_encode`, `levenshtein`, `load_api_data`, `load_api_data_into_temp_dataset`) : supprimer, ou les transformer en pages « natif » (`levenshtein` → `EDIT_DISTANCE`, `detect_anomalies` → `ML.DETECT_ANOMALIES`, `classify_text` → `AI.CLASSIFY`).
- [ ] Les `use_cases/*.md` sont générés par un LLM (`bigfun/utils.py`, Gemini 2.0) : en relire un échantillon, retirer les exemples faux ou creux. Du contenu généré de faible qualité nuit au référencement.
- [ ] Les 31 tickets ouverts : fermer avec une phrase ceux qui ne seront pas faits (la plupart datent de 2022-2023), répondre au #201, garder ceux qui restent vrais.

---

## 6. Le dépôt et l'outillage

### 6.1 Passer à uv

- [ ] `uv.lock` et `uv sync` pour le développement ; `uv run bigfun ...` dans la documentation et les workflows.
- [ ] Retirer `uv` des dépendances d'exécution du paquet (il est listé dans `dependencies`).
- [ ] Workflows : `astral-sh/setup-uv` au lieu de `setup-python` + `pip install -e .`.
- [ ] Publication PyPI : `uv build` puis `uv publish` avec Trusted Publishing (sans jeton), comme sur BI Components.

### 6.2 Dépendances

- [ ] Séparer les dépendances : `mkdocs-material`, `mkdocs-awesome-nav` et `google-genai` ne servent qu'à la documentation et à la génération ; les mettre dans un extra `docs` pour ne pas les installer avec la CLI.
- [ ] Fixer des bornes de version sur les dépendances (aucune aujourd'hui).
- [ ] `requires-python = ">=3.10"` : Python 3.10 n'est plus maintenu depuis octobre 2026 ; passer à `>=3.11` (l'image des fonctions est déjà en 3.11), envisager 3.12.
- [ ] Les workflows utilisent `python-version: 3.x` (3.15 aujourd'hui) : fixer la version.
- [ ] Les `requirements` des fonctions Python ne sont pas épinglés (`requests`, `pandas`, `googlemaps`, `google-cloud-aiplatform`...) : un redéploiement peut casser une fonction sans prévenir. Épingler, et retirer `google-cloud-aiplatform` avec les fonctions IA.
- [ ] Image de base des fonctions (`ghcr.io/astral-sh/uv:python3.11-bookworm-slim`) : passer à une version plus récente de Python et de Debian.
- [ ] MkDocs : la version 1 n'évolue plus et l'équipe de Material a lancé Zensical (le build affiche déjà l'avertissement). Rien d'urgent, à suivre ; ne pas migrer avant d'avoir nettoyé.

### 6.3 Qualité et CI

- [ ] **Remettre le lint au vert** : `end-of-file-fixer` et `trailing-whitespace` échouent sur `geocode_fr.yaml`, `format_readable_quantity.yaml`, `format_readable_size.yaml` (un `pre-commit run --all-files` suffit).
- [ ] Mettre à jour les hooks de `pre-commit` (versions de 2024) ; remplacer `isort` et `mypy` par `ruff` (formatage et lint) ; activer `check-yaml` et `bandit`, commentés.
- [ ] Les actions GitHub en `@v4` / `@v5` tournent sur Node 20, déprécié : passer aux versions suivantes.
- [ ] **Un test par fonction déployée**, lancé chaque semaine contre les datasets publics, à partir des exemples des YAML : une fonction cassée doit se voir avant l'utilisateur (le cas de `get_webpage_data`).
- [ ] **Déployer les fonctions publiques depuis la CI** au merge (ticket #40), au lieu de déploiements manuels : ce qui est dans `main` est ce qui tourne.
- [ ] Construire la documentation en mode strict (`mkdocs build --strict`) sur chaque pull request pour attraper les liens cassés.
- [ ] Un `CLAUDE.md` à la racine : la structure, la façon de tester et de déployer une fonction, les règles de ce nettoyage. Les agents de code feront le reste du nettoyage bien plus vite avec.

---

## 7. Le site, le trafic et la qualité (faisable tout de suite)

### 7.1 Les pages de fonctions (le premier actif de trafic)

- [ ] **Titres orientés recherche** : aujourd'hui `send_mail - BigFunctions` ; viser « Send an email from BigQuery in SQL · send_mail ». Même chose pour les 30 pages les plus vues (§1).
- [ ] **Descriptions** : aujourd'hui « BigFunction send_mail is a BigQuery function which Sends an email ». Les réécrire en une phrase utile.
- [ ] **Une section « Nativement dans BigQuery »** sur chaque page où c'est possible (§4).
- [ ] **Les pages des fonctions retirées deviennent des pages « Comment faire X nativement »**, à la même adresse (§0).
- [ ] Vérifier que chaque page a un exemple qui marche, copiable, avec le dataset de la bonne région.

### 7.2 La page d'accueil et les messages

- [ ] Retirer ce qui n'est plus vrai : « 150+ fonctions » (le nombre baissera), « 40+ contributors make BigFunctions shine », la « SQL Data Stack » et l'article Medium de 2023.
- [ ] Mettre l'exemple « KPIs du jour par e-mail » en premier : c'est la meilleure démonstration du site.
- [ ] Dire clairement ce que fait BigFunctions aujourd'hui : **des actions depuis le SQL** (e-mail, Slack, Sheets, HTTP, fichiers), plus une collection de recettes.
- [ ] Préparer l'emplacement de l'axe « rapport planifié » avec BI Components (analyse stratégique, §6), sans l'annoncer avant le prototype.

### 7.3 Liens et confiance

- [ ] **Liens croisés** : BigFunctions ↔ unytics.io ↔ BI Components ↔ profil GitHub. Aujourd'hui le dépôt reçoit plus de visites de unytics.io que de Google.
- [ ] La page « Partner with us » : remplacer le lien d'agenda générique par l'offre de conseil d'unytics.io (prise de rendez-vous, cas clients).
- [ ] Le lien d'invitation Slack (`zt-1gbv491mu...`) redirige encore vers une invitation : vérifier qu'elle est active, et que l'espace Slack est suivi ; sinon, renvoyer vers les discussions GitHub.
- [ ] Le README du dépôt : mêmes corrections que la page d'accueil, et un mot sur l'état du projet (maintenu, périmètre réduit).
- [ ] Un fichier `SECURITY.md` et une page « Données et sécurité » : ce qui sort du projet de l'appelant, où, pour combien de temps.

### 7.4 Pour les moteurs et les assistants

- [ ] **`llms.txt` et `llms-full.txt`** (404 aujourd'hui), comme sur BI Components : la liste des fonctions avec une phrase et un exemple chacune. Les assistants qui écrivent du SQL BigQuery peuvent alors les citer.
- [ ] Vérifier le sitemap dans Google Search Console (192 adresses), et ses erreurs.
- [ ] Image de partage par page (aujourd'hui la même partout) : au minimum pour les 30 pages principales.
- [ ] Le cache Cloudflare : ajouter au workflow de déploiement la purge de `unytics.io/bigfunctions` (comme sur unytics.io et BI Components), avec un jeton Cloudflare limité à *Cache Purge* et *Zone Read*.

---

## 8. Ordre et charge

| Étape | Contenu | Charge |
|---|---|---|
| 1 | Mesurer (§1) | 1 jour |
| 2 | Retirer ou réparer le cassé et le risqué : IA (§2.1), données sensibles (§2.2), `run_python`, `sleep`, fonctions internes (§5), Teams (§3) | 2 jours |
| 3 | Lint vert, uv, dépendances, versions (§6.1, §6.2, une partie de §6.3) | 1 à 2 jours |
| 4 | Pages : titres et descriptions des 30 premières, section « natif », page d'accueil, liens croisés, `llms.txt` (§7) | 2 à 3 jours |
| 5 | Dépréciations SQL (§2.3, §2.4), vérification des fonctions externes (§3), tickets | Au fil de l'eau, 1 jour par mois |
| 6 | Tests hebdomadaires et déploiement par la CI (§6.3) | 2 jours, une fois |

Total : environ **une à deux semaines de travail**, dont la moitié peut être faite par un agent de code une fois le `CLAUDE.md` écrit et les décisions de §1 prises.
