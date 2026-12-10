---
title: To-do de nettoyage (décembre 2026)
search:
  exclude: true
robots: noindex, nofollow
---

# BigFunctions : to-do de nettoyage

*Décembre 2026. Note interne, non indexée. Elle accompagne l'[analyse stratégique](analyse-strategique-2026-12.md) : nettoyer le catalogue (170 fonctions), remettre le dépôt en état et améliorer ce qui se voit du site, sans relancer le projet. Les équivalents natifs cités sont ceux de la documentation de BigQuery à cette date ; ceux marqués « à vérifier » doivent être testés avant d'écrire la page de remplacement.*

*Mise à jour du 9 décembre : les chiffres d'usage des fonctions Python (§1) sont mesurés, et les décisions qui en découlent sont reportées dans chaque section : liste arrêtée des suppressions en §2.0 (IA avec équivalent natif, Airbyte, fonctions internes) ; `sleep`, `prophet` et `generate_face_embedding` sont gardées, ainsi que les fonctions inutilisées qui ont du sens ; les datasets temporaires et les scheduled queries ont leur propre section (§5.1).*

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

- [x] **Appels par fonction Python**, sur 12 mois et 90 jours (fait le 9 décembre, résultats ci-dessous). Pour les fonctions SQL et JS, l'usage n'est pas mesurable : elles tournent dans le projet de l'appelant.
- [ ] **Coût mensuel** par service : Cloud Run, SendGrid, API Google Maps, Vertex AI, ipinfo, Apify.
- [ ] **Trafic des pages** dans Plausible (déjà installé sur le site) : les 30 pages les plus vues, les recherches d'entrée.
- [ ] **Google Search Console** pour `unytics.io` : vérifier que le site y est, relever les requêtes qui amènent sur `/bigfunctions/`.
- [ ] Ranger le résultat dans un tableau (fonction, appels 90 j, projets distincts, coût, vues de la page) : c'est lui qui tranche les cas « à décider » ci-dessous.

### 1.1 Résultats : usage des fonctions Python (au 9 décembre 2026)

Source : `bigfunctions.logs.mv_remote_functions_logs`, la vue matérialisée des journaux Cloud Run (une ligne par appel). Les tables brutes (`run_googleapis_com_stdout`, `run_googleapis_com_requests`, plus de 200 Go chacune) ne doivent pas être requêtées directement ; filtrer toujours sur `day`. « Échecs » regroupe tout ce qui n'est pas `success` : `started` (appel sans statut final), `assertion_error` (entrée invalide), `error`, `quota_error`.

**Sur 57 fonctions Python, 39 ont été appelées en 12 mois.** Les plus utilisées :

| Fonction | Utilisateurs 12 mois | Utilisateurs 90 j | Appels 12 mois | Échecs |
|---|---|---|---|---|
| `sleep` | 2 379 | 1 050 | 25 345 | ~0 % |
| `send_mail` | 97 | 43 | 13 078 | 4 % |
| `exchange_rate` | 76 | 36 | 42 M | ~0 % |
| `send_google_chat_message` | 69 | 41 | 109 398 | ~0 % |
| `send_slack_message` | 54 | 30 | 58 313 | **34 %** |
| `post` / `get` | 50 / 43 | 34 / 14 | 44 884 / 4 151 | faibles |
| `geocode` | 41 | 6 | 50 602 | **97 %** |
| `faker` | 29 | 6 | 33 097 | ~0 % |
| `ip2country` | 28 | 14 | 5,2 M | 1,6 % |
| `send_teams_message` | 20 | 5 | 4 261 | 11 % |
| `load_file_into_temp_dataset` | 11 | 5 | 31 719 | **40 %** |

Le noyau réellement utilisé, ce sont les **notifications** (e-mail, Google Chat, Slack), **HTTP** (`post`, `get`), le **taux de change** et la **géolocalisation d'IP** : des fonctions qui ont besoin du réseau, ce que BigQuery ne fait pas nativement.

**Cassées ou presque** (plus d'un tiers d'échecs) : `geocode` (97 %), `validate_address` (95 %), `reverse_geocode` (87 %), `send_mail_with_gmail` et `send_sms` (100 %), `get_webpage_data` (100 %), `load_file_into_temp_dataset` (40 %), `send_slack_message` (34 %).

**Zéro appel en 12 mois** (fonctions Python présentes dans le dépôt) : `generate_categories`, `generate_face_embedding`, `sentiment_score`, `detect_sensitive_info`, `load_saas_data_into_temp_dataset`, `get_github_data`, `load_pinterest_report_into_temp_dataset`, `load_duckdb_database_into_temp_dataset`, `get_data_from_apify`, `export_to_datastore`, `export_to_storage`, `trigger_dataform`, `send_mail_with_sendgrid`, `send_teams_adaptive_card`, `html2pdf`, `ip_range2ip_networks`, `list_scheduled_queries`, `generate_website` (wip), `_export_table_to_unytics`, `create_temp_dataset`. Les procédures qui les appellent (`load_saas_data`, `load_pinterest_report`, `load_duckdb_database`...) sont donc à zéro aussi.

**Services Cloud Run sans fonction dans le dépôt** : `classify-text` (38 431 appels, 1 seul utilisateur, aucun depuis mars 2026) et `categorize-datasets` (1 appel). [ ] Supprimer ces services Cloud Run.

---

## 2. Fonctions à retirer : BigQuery le fait nativement

### 2.0 Décisions arrêtées (9 décembre)

**Principe** : on supprime ce qui est sans objet ou risqué ; une fonction inutilisée mais qui a du sens **reste** (elle ne coûte rien sur Cloud Run tant qu'elle n'est pas appelée).

**À supprimer** :

| Fonctions | Raison |
|---|---|
| `ask_ai`, `categorize`, `generate_categories`, `sentiment_score`, `translate`, `get_webpage_data`, `generate_sql`, `ask_my_data`, `ask_appstore_reviews` | IA avec un équivalent natif dans BigQuery (`AI.GENERATE`, `AI.CLASSIFY`, `AI.SCORE`...) ; les trois dernières passent par `ask_ai` |
| Services Cloud Run `classify-text`, `categorize-datasets` | plus de code dans le dépôt ; `classify-text` sans appel depuis mars 2026 |
| `load_saas_data`, `load_saas_data_into_temp_dataset`, `get_github_data` | Airbyte : 0 appel en 12 mois, Airbyte Serverless en sommeil |
| `_export_table_to_unytics`, `export_table_to_unytics`, `create_temp_dataset` | internes, publiques par accident, 0 appel |
| `generate_website` (`wip/`) | jamais terminée, 0 appel |
| `deidentify`, `detect_sensitive_info` | Sensitive Data Protection le fait nativement ; envoyer des données personnelles à un tiers pour les masquer est un contresens |
| `run_python` | code arbitraire sur l'infrastructure d'Unytics ; les UDF Python natives le font chez l'appelant |

**Gardées** :

- `prophet`, `prophet_table` : **utilisée en production**, pas seulement en test. Gina Tricot l'appelle quasi chaque jour depuis février 2025 (10 610 appels, 206 jours, encore aujourd'hui) ; un compte de service `jd-meateater-site` environ chaque semaine depuis janvier 2026 ; trois comptes gmail.com presque chaque jour de décembre 2024 à juillet 2026. [ ] Ajouter sur la page l'équivalent `AI.FORECAST` / `ML.FORECAST`, sans la déprécier.
- `generate_face_embedding` : détecte le visage (RetinaFace) **et** calcule un embedding de reconnaissance faciale (Facenet512). BigQuery n'a pas d'équivalent complet : `ML.ANNOTATE_IMAGE` (`FACE_DETECTION`) fait la détection, rien ne fait l'embedding d'identité. Bon exemple de travail sur des données non structurées (avec les *object tables*). [ ] Corriger la description (le vecteur fait 512 valeurs, pas 4 096). [ ] Avertir sur la page : photos de visages et embedding biométrique (RGPD, article 9) ; pour des données réelles, déployer la fonction dans son propre projet.
- Sans usage mais utiles : `export_to_storage`, `export_to_datastore`, `export_table_to_datastore`, `trigger_dataform`, `send_mail_with_sendgrid`, `send_teams_adaptive_card` (à migrer vers Workflows), `html2pdf`, `ip_range2ip_networks`, `list_scheduled_queries`, `get_data_from_apify`, `get_meteo`, `load_pinterest_report*`, `load_duckdb_database*`, `list_public_datasets`.
- `detect_language` (JS, gratuite).

Les fonctions cassées (`geocode`, `validate_address`, `reverse_geocode`, `send_sms`, `send_mail_with_gmail`, `send_slack_message`) sont à **réparer** (§3) ; on ne les retire que si la réparation n'en vaut pas la peine.

Les tableaux qui suivent gardent le détail des équivalents natifs ; en cas de différence, ce §2.0 fait foi.

### 2.1 IA générative (toutes en Python, sur l'infrastructure d'Unytics)

**L'usage confirme le retrait** : sur 12 mois, `ask_ai` a eu 30 utilisateurs mais 1 seul sur les 90 derniers jours (21 % d'échecs) ; `translate` 3 utilisateurs sur 90 jours (21 % d'échecs) ; `categorize` 2 appels ; `get_webpage_data` 8 appels, tous en échec ; `generate_categories` et `sentiment_score` aucun. `generate_sql`, `ask_my_data` et `ask_appstore_reviews` passent par `ask_ai`. Les retirer toutes ensemble, en commençant par celles à zéro appel (coupure directe, sans période de dépréciation), et prévenir les 3 utilisateurs de `translate` avec l'équivalent natif.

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
| `generate_face_embedding` | Pas d'équivalent complet : `ML.ANNOTATE_IMAGE` (`FACE_DETECTION`) pour la détection seule | [x] **Garder** (§2.0), avec un avertissement sur les données biométriques |
| `detect_language` (JS) | `AI.GENERATE`, `ML.UNDERSTAND_TEXT` (à vérifier) | [ ] Garder (gratuit, JS) mais citer l'alternative |

### 2.2 Données sensibles

| Fonction | Équivalent natif | Action |
|---|---|---|
| `deidentify` | Sensitive Data Protection (désidentification, intégration BigQuery) | [ ] Retirer : envoyer des données personnelles au Cloud Run d'un tiers pour les masquer est un contresens (2 appels en 12 mois) |
| `detect_sensitive_info` | Sensitive Data Protection (profilage natif des tables BigQuery) | [ ] Retirer, même raison (0 appel) |

### 2.3 Machine learning et statistiques

| Fonction | Équivalent natif | Action |
|---|---|---|
| `prophet`, `prophet_table` | `AI.FORECAST` (TimesFM), `ML.FORECAST` avec `ARIMA_PLUS` | [x] **Garder** : utilisée en production (§2.0) ; citer l'équivalent natif sur la page |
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
| `run_python` | Exécute du code arbitraire sur l'infrastructure d'Unytics ; les UDF Python natives le font chez l'appelant, avec paquets PyPI | [ ] Retirer en priorité (risque de sécurité et de coût ; 16 appels en 12 mois) |
| `sleep` | ~~Occupe un Cloud Run pour attendre~~ | [x] **Garder** : c'est de loin la fonction la plus utilisée (1 050 utilisateurs sur 90 jours, 2 379 sur 12 mois). Probablement la porte d'entrée de ceux qui découvrent BigFunctions : soigner sa page et y renvoyer vers les fonctions utiles |
| `list_public_datasets` | La console et Analytics Hub le font | [x] Garder la fonction (7 utilisateurs en 12 mois) ; supprimer seulement la scheduled query « get bigquery public data », qui échoue chaque jour (§5.1) |

### 2.6 Remplacées par BI Components

| Fonction | Action |
|---|---|
| `chart` (Chart.js), `sankey_chart` (Google Charts) | [ ] Déprécier ; la page renvoie vers BI Components pour les graphiques, et vers l'axe « rapport planifié » de l'analyse stratégique |
| `explore_table`, `explore_column`, `explore_dataset` | [ ] À décider avec l'usage : Gemini dans BigQuery (*data insights*) et les profils de données Dataplex font une partie du travail. Procédures SQL, sans coût pour Unytics : peuvent rester |

---

## 3. Fonctions à vérifier une par une (elles dépendent d'un service externe)

Pour chacune : l'appeler avec l'exemple de sa page, corriger ou retirer, noter la date du test.

- [ ] `send_teams_message`, `send_teams_adaptive_card` : Microsoft a retiré les connecteurs Office 365 / webhooks entrants de Teams au profit de Workflows. `send_teams_message` a encore 5 utilisateurs sur 90 jours (11 % d'échecs) : les migrer toutes les deux vers les URL de Workflows (`send_teams_adaptive_card` : 0 appel, mais gardée).
- [ ] `geocode_fr` : l'API Adresse de data.gouv.fr a migré vers la Géoplateforme de l'IGN (à vérifier).
- [ ] `get_google_trends`, `load_google_trends` : reposent sur une API non officielle, souvent bloquée. Le dataset public `bigquery-public-data.google_trends` couvre les recherches les plus fréquentes.
- [ ] `get_appstore_reviews`, `get_playstore_reviews` : du scraping, fragile.
- [ ] **Retirer les fonctions Airbyte** : `load_saas_data`, `load_saas_data_into_temp_dataset`, `get_github_data`. Zéro appel en 12 mois, et le projet Airbyte Serverless est en sommeil. Coupure directe, sans période de dépréciation ; les pages renvoient vers dlt ou les connecteurs natifs (BigQuery Data Transfer Service, Datastream). Retirer aussi la dépendance `airbyte_serverless` et les images associées.
- [ ] `load_pinterest_report`, `load_pinterest_report_into_temp_dataset`, `load_duckdb_database`, `load_duckdb_database_into_temp_dataset` : 0 appel, mais gardées (§2.0) ; vérifier qu'elles marchent encore (API Pinterest).
- [ ] `exchange_rate` : 42 millions d'appels en 12 mois, 36 utilisateurs sur 90 jours. Vérifier la source, ses conditions d'usage et son coût : c'est la fonction qui pèse le plus sur le Cloud Run. `get_meteo` : 0 appel sur 90 jours, gardée ; vérifier qu'elle marche.
- [ ] `get_data_from_apify` : 0 appel, gardée ; vérifier l'API et le coût.
- [ ] `send_sms`, `send_mail_with_gmail` : 100 % d'échecs ; réparer ou retirer.
- [ ] `send_slack_message` : 34 % d'échecs pour 30 utilisateurs sur 90 jours ; regarder les messages d'erreur (`status_info`) et corriger en priorité.
- [ ] `refresh_tableau`, `refresh_powerbi` : versions d'API.
- [ ] `ip2asn`, `ip2country`, `ip2country_name`, `ip2continent`, `ip2continent_name` : base `maxminddb` et jeton ipinfo, date de mise à jour de la base.
- [ ] `geocode`, `reverse_geocode`, `validate_address` : **cassées** (97 %, 87 % et 95 % d'échecs). Clé Google Maps payée par Unytics : réparer avec la clé de l'appelant (le mécanisme de secrets existe), ou retirer.
- [ ] Zéro appel en 12 mois, gardées (§2.0) ; vérifier qu'elles marchent : `html2pdf`, `export_to_datastore`, `export_table_to_datastore`, `export_to_storage`, `trigger_dataform`, `send_mail_with_sendgrid`, `ip_range2ip_networks`, `list_scheduled_queries`.

---

## 4. Ce qui reste, et qu'il faut garder propre

Ces fonctions sont le cœur utile du catalogue : des **actions** et des **formats** que BigQuery ne fait pas seul.

- **Actions** : `send_mail`, `send_mail_with_excel`, `send_mail_with_gmail`, `send_mail_with_sendgrid`, `send_slack_message`, `send_google_chat_message`, `post`, `get`, `get_json`, `upload_to_gsheet`, `upload_table_to_gsheet`, `export_to_pubsub`, `export_to_storage`, `trigger_dataform`, `refresh_*`.
- **Chargement** : `load_file`, `load_file_into_temp_dataset` (40 % d'échecs, à regarder), `get_webpage_metadata`, `get_webpage_structured_data`.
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

- [ ] `_export_table_to_unytics`, `export_table_to_unytics`, `create_temp_dataset` : internes à Unytics, 0 appel en 12 mois. Les retirer des datasets publics.
- [ ] Le dossier `wip/` (`explore_events`, `explore_funnels`, `generate_website`, `list_bigquery_resources_in_current_project`) : finir ou supprimer. `generate_website` a des quotas, donc semble déployée : vérifier.
- [ ] Six pages de `use_cases/` sans fonction (`classify_text`, `detect_anomalies`, `gap_encode`, `levenshtein`, `load_api_data`, `load_api_data_into_temp_dataset`) : supprimer, ou les transformer en pages « natif » (`levenshtein` → `EDIT_DISTANCE`, `detect_anomalies` → `ML.DETECT_ANOMALIES`, `classify_text` → `AI.CLASSIFY`).
- [ ] Les `use_cases/*.md` sont générés par un LLM (`bigfun/utils.py`, Gemini 2.0) : en relire un échantillon, retirer les exemples faux ou creux. Du contenu généré de faible qualité nuit au référencement.
- [ ] Les 31 tickets ouverts : fermer avec une phrase ceux qui ne seront pas faits (la plupart datent de 2022-2023), répondre au #201, garder ceux qui restent vrais.

### 5.1 Datasets temporaires et scheduled queries du projet `bigfunctions`

**Constat (9 décembre).** `load_file_into_temp_dataset` crée **un dataset `temp_<uuid>` par appel** et donne `roles/bigquery.dataOwner` à l'appelant dessus (`create_temp_dataset` dans `bigfun/templates/function_py.py`). Les tables expirent au bout d'1 h, mais les datasets vides restent : **14 820 en région US** (le plus ancien d'avril 2025, environ 740 de plus par mois), environ 230 en `southamerica-east1`, 6 en `europe-west1`. La procédure `delete_empty_datasets` existe mais n'est planifiée nulle part (aucune exécution en 180 jours).

Les trois scheduled queries du projet ont été créées à la main dans la console ; aucune n'est dans le dépôt `unytics/terraform` :

| Scheduled query | Région | Rôle | État |
|---|---|---|---|
| init functions | EU | appelle `ip2country` et `ip2asn` toutes les heures : garde le Cloud Run chaud, et son code d'initialisation retélécharge la base IPinfo une fois par jour | fonctionne |
| get bigquery public data | US | catalogue des tables publiques (`list_public_datasets`, `list_dataset_tables`) | échoue chaque jour (`fully_qualified_dataset must follow PROJECT.DATASET`) |
| Export GCP Release Notes | US | export des notes de version GCP | ne tourne plus : « The transfer is missing a user » (créée avec un compte personnel) |

À faire :

- [ ] **Corriger à la source** : un dataset `temp` fixe par région, créé par Terraform (gabarit de `generate_terraform.py`, comme les 39 datasets publics) avec une expiration des tables d'1 h. `load_file_into_temp_dataset` y écrit une table `temp.<uuid>` puis donne `roles/bigquery.dataViewer` **sur cette table seulement** à l'appelant (`GRANT ... ON TABLE`) : chacun ne voit que ses données, et plus aucun dataset n'est créé. Possible maintenant parce qu'il ne reste qu'une fonction qui crée une seule table ; les fonctions Airbyte, qui créaient un nombre inconnu de tables, sont retirées (§3).
- [ ] À défaut, solution minimale : à chaque appel, la fonction supprime quelques datasets `temp_*` de plus d'un jour avec `drop schema` sans `CASCADE` (échoue si le dataset n'est pas vide, donc sans risque).
- [ ] **Purger une fois** les ~15 000 datasets vides existants, région par région, par un script `bq rm` en parallèle (droits d'administrateur nécessaires).
- [ ] « get bigquery public data » : la supprimer (la fonction `list_public_datasets` reste). Elle tourne elle aussi sous `bigfunction@`.
- [ ] « Export GCP Release Notes » : la supprimer si elle ne sert plus, sinon la réattribuer à un compte de service.
- [ ] « init functions » : la reprendre dans Terraform (`google_bigquery_data_transfer_config`) avec un compte de service dédié (aujourd'hui elle tourne sous `bigfunction@`, qui n'exécute plus aucune fonction : à migrer avant de supprimer ce compte).
- [ ] Dépôt `unytics/terraform` : le `terraform.tfstate` est commité, sans backend distant ; passer à un backend GCS.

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
| 2 | Retirer ce qui n'est pas utilisé (zéro appel, Airbyte, IA : §1.1, §2.1, §3), réparer ou retirer le cassé (`geocode`, `send_slack_message`, Teams...), retirer le risqué (données sensibles, `run_python`), datasets temporaires et scheduled queries (§5.1) | 2 à 3 jours |
| 3 | Lint vert, uv, dépendances, versions (§6.1, §6.2, une partie de §6.3) | 1 à 2 jours |
| 4 | Pages : titres et descriptions des 30 premières, section « natif », page d'accueil, liens croisés, `llms.txt` (§7) | 2 à 3 jours |
| 5 | Dépréciations SQL (§2.3, §2.4), vérification des fonctions externes (§3), tickets | Au fil de l'eau, 1 jour par mois |
| 6 | Tests hebdomadaires et déploiement par la CI (§6.3) | 2 jours, une fois |

Total : environ **une à deux semaines de travail**, dont la moitié peut être faite par un agent de code une fois le `CLAUDE.md` écrit et les décisions de §1 prises.
