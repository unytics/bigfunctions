---
title: Analyse stratégique (décembre 2026)
search:
  exclude: true
robots: noindex, nofollow
---

# BigFunctions : analyse stratégique

*Décembre 2026. Rapport interne, non indexé, non listé dans la navigation. Il est écrit d'un point de vue extérieur et indépendant : il dit aussi ce qui ne va pas. Les chiffres viennent du dépôt, de l'API GitHub, de PyPI et de la documentation de BigQuery au 9 décembre 2026. Les données d'usage réelles (appels aux fonctions publiques, trafic Plausible) ne sont pas accessibles d'ici : elles sont la première chose à regarder (§9).*

---

## 0. En une page

**Ce qu'est BigFunctions aujourd'hui.** Deux choses en une :

1. **Un catalogue de 170 fonctions BigQuery** déployées dans des datasets publics (une par région), appelables **sans installation** : `select bigfunctions.eu.send_mail(...)`. Un tiers sont du SQL ou du JavaScript qui tournent dans BigQuery ; un tiers sont des *remote functions* Python qui tournent sur le Cloud Run d'Unytics.
2. **Un framework** (`bigfun`) : un fichier YAML par fonction, une CLI qui teste, déploie et génère la documentation.

**Le contexte a changé.** BigFunctions est né en 2022, avant les agents de code. Sa promesse, « une bibliothèque de fonctions prêtes à l'emploi plutôt que de les écrire », reposait sur le coût d'écriture d'une fonction. Ce coût est tombé presque à zéro : un analyste demande à Claude ou à Gemini une fonction de Levenshtein, un parseur d'URL ou un envoi d'e-mail, et l'obtient en deux minutes, dans son projet. BigQuery a de son côté intégré l'essentiel de ce qui manquait : fonctions d'IA natives en SQL (`AI.GENERATE`, `AI.CLASSIFY`, `AI.IF`, `AI.SCORE`...), UDF Python avec paquets PyPI. Enfin, beaucoup d'usages ne passent plus par le SQL du tout : l'utilisateur parle à BigQuery depuis Claude et programme une tâche qui lui envoie un e-mail selon les résultats.

**Verdict.** Comme **bibliothèque de fonctions** et comme **framework**, BigFunctions a perdu l'essentiel de sa raison d'être, et le projet est de fait en sommeil depuis mi-2025. Il garde trois actifs réels : **une marque et 761 étoiles**, **170 pages indexées qui répondent à des recherches précises** (« send email from BigQuery », « BigQuery levenshtein »), et **une infrastructure qui sait exécuter du code et envoyer des e-mails depuis une requête SQL, sans rien installer**. Ces actifs valent plus comme **canal d'acquisition** (pour l'activité de conseil et pour BI Components) que comme produit.

**Recommandation.**

- **Ne pas réinvestir dans le catalogue ni dans le framework.** Les maintenir en mode minimal, propre et honnête : réparer ou retirer ce qui est cassé, renvoyer vers les fonctions natives de BigQuery quand elles existent.
- **Tester un seul axe neuf, court et mesuré : le pont avec BI Components.** Une fonction qui transforme une question en un **rapport visuel hébergé, aux chiffres exacts, envoyé par e-mail à heure fixe**, depuis une requête planifiée. C'est le seul axe qui s'appuie sur ce que BigFunctions sait faire et que les assistants font mal (§6).
- **Budget : un à deux jours par mois**, plus un prototype de deux semaines pour l'axe neuf, avec un critère d'arrêt écrit à l'avance.

---

## 1. L'état des lieux, en chiffres

| Indicateur | Valeur | Lecture |
|---|---|---|
| Création | août 2022 | Avant les agents de code |
| Étoiles / forks | 761 / 69 | Honorable pour une niche BigQuery |
| Contributeurs | 38, dont 1 à 1 211 commits et les suivants à 13 ou moins | Projet d'un seul mainteneur |
| Fonctions | 170 : 56 SQL, 56 Python (remote), 19 JS, 28 procédures, 11 autres | Le catalogue n'a presque plus grandi depuis 2025 |
| Répartition | 102 *transform*, 24 *load*, 22 *take actions*, 12 *utils*, 6 *explore* | 60 % de transformations, la partie la plus facile à remplacer |
| Fonctions avec quotas (coût porté par Unytics) | 40 | Envoi d'e-mails, appels HTTP, IA, géocodage, Google Sheets... |
| Activité | ~260 commits de décembre 2024 à mai 2025, puis 6 commits en 2026 | En sommeil |
| Dernière version PyPI | 0.36, mai 2025 | Le framework n'évolue plus |
| Téléchargements PyPI | 1 500 à 2 100 par mois (août-novembre 2026, sans miroirs) | Difficile à interpréter : une partie vient de CI et de robots |
| Trafic GitHub (14 derniers jours) | 170 vues, 115 visiteurs uniques ; 16 venus de unytics.io, 6 de Google | Faible : le dépôt n'est plus une porte d'entrée |
| Tickets ouverts | 31, dont la majorité de 2022-2023 | Signal d'abandon pour un visiteur |
| CI | Le lint (`pre-commit`) est rouge sur `main` | Signal d'abandon pour un contributeur |

**Ce qui est cassé et visible.**

- `get_webpage_data` appelle `gemini-1.5-pro`, retiré par Google (ticket #201 ouvert depuis janvier 2026, sans réponse). `categorize` et `generate_categories` utilisent aussi des modèles 1.5. `ask_ai` utilise `gemini-2.0-flash-001` : à vérifier, ces modèles ont une durée de vie courte.
- Une fonction publique qui ne marche plus est pire qu'une fonction absente : l'utilisateur l'appelle depuis son projet, obtient une erreur, et ne revient pas.

---

## 2. La question de fond : à quoi sert une bibliothèque de fonctions quand l'IA écrit le code ?

L'intuition de départ est juste et il faut la suivre jusqu'au bout. Elle ne frappe pas toutes les fonctions de la même façon.

| Famille | Exemples | Ce qui la remplace aujourd'hui | Valeur restante de BigFunctions |
|---|---|---|---|
| **Transformations pures** (SQL / JS) | `levenshtein`, `camel2snake`, `parse_url`, `json_*`, `array_*`, `z_scores` | Un LLM l'écrit en une minute ; `bqutil.fn` (Google, 1,3 k étoiles) en couvre une partie ; beaucoup existent nativement | **Quasi nulle**, sauf comme page qui répond à une recherche Google |
| **IA** | `ask_ai`, `categorize`, `sentiment_score`, `translate`, `generate_sql` | `AI.GENERATE`, `AI.CLASSIFY`, `AI.IF`, `AI.SCORE`, `AI.GENERATE_TABLE` : natifs, facturés au client, sur ses données, dans son projet | **Négative** : plus chère pour Unytics, moins bonne, et elle fait sortir les données du projet du client |
| **Chargement** (`load`) | `load_file`, `get`, `get_json`, `get_github_data`, `load_saas_data` | dlt, Airbyte, Fivetran ; une UDF Python native avec connexion réseau ; un agent qui écrit le script | **Faible à moyenne** : pratique pour un essai, rarement acceptable en production |
| **Actions** (`take_actions`) | `send_mail`, `send_slack_message`, `upload_to_gsheet`, `refresh_tableau`, `export_to_pubsub` | Tâches planifiées d'un assistant (Claude, Gemini) avec connecteurs ; reverse ETL (Hightouch, Census) ; n8n / Zapier | **Moyenne** : c'est la seule famille où « une ligne de SQL, rien à installer » reste vraiment différent |
| **Exploration** | `explore_table`, `explore_column`, `explore_funnels` | Un assistant connecté à BigQuery fait la même chose en conversation | **Faible** |

**Le framework** (`bigfun`) subit la même pression : écrire un YAML, déployer un Cloud Run et une connexion BigQuery était un vrai service en 2022. En 2026, les UDF Python natives installent des paquets PyPI sans Cloud Run, Dataform et dbt gèrent le déploiement des fonctions SQL, et un agent de code écrit la fonction et son test. Le framework reste propre, mais il ne résout plus un problème que les équipes ont.

**Et le scénario « Claude + BigQuery + tâche planifiée » ?** Il remplace en effet une bonne partie de l'usage « m'envoyer mes KPIs chaque matin ». Il a pourtant des limites, qui sont exactement là où un produit peut encore se placer :

- **il dépend d'un compte d'assistant** pour chaque personne qui crée la tâche, avec les bons connecteurs, et chaque exécution coûte des appels de modèle ;
- **le modèle peut écrire les chiffres** : dans un rapport envoyé à un comité de direction, rien ne garantit que le nombre du texte est celui de la requête ;
- **le résultat est un message**, pas un rapport visuel partageable, stable, qu'on peut archiver et comparer d'une semaine à l'autre ;
- **la gouvernance est faible** : la tâche vit dans le compte d'une personne, pas dans le projet de données de l'équipe.

---

## 3. Le paysage

| Alternative | Ce qu'elle fait mieux | Ce qu'elle ne fait pas |
|---|---|---|
| **Écrire la fonction avec un LLM** | Sur mesure, gratuit, dans le projet du client | Ne se partage pas, ne se documente pas, pas d'infrastructure pour les actions |
| **Fonctions natives de BigQuery** (IA, UDF Python, JS) | Officielles, facturées au client, données qui ne sortent pas | Pas d'envoi d'e-mail ou de message tout fait ; il faut une connexion et du code |
| **`bigquery-utils` / `bqutil.fn`** (Google) | 1,3 k étoiles, porté par Google, transformations courantes | Pas d'actions, pas d'IA, pas de chargement |
| **Assistants avec tâches planifiées** (Claude, Gemini, ChatGPT) | Zéro code, conversation, e-mail et Slack via connecteurs | Comptes par personne, chiffres écrits par le modèle, pas de rapport visuel durable, hors du projet de données |
| **Reverse ETL** (Hightouch, Census) | Actions vers des SaaS à grande échelle, gouvernées | Payant, lourd pour « un e-mail le lundi » |
| **dbt / Dataform** | Orchestration et déploiement du SQL | Pas d'actions, pas de fonctions remote |
| **Développement maison** | Contrôle total | Coût de maintenance, chaque équipe refait la même chose |

**Conclusion sur le paysage.** BigFunctions n'a plus d'avantage net sur les transformations et l'IA. Il garde un avantage étroit sur **les actions sans installation**, et cet avantage n'a de valeur que si le résultat est meilleur qu'un message d'assistant : **un rapport exact, visuel, partageable**. C'est ce qui mène à BI Components (§6).

---

## 4. Forces

1. **La démonstration « une ligne de SQL envoie un e-mail »** reste frappante. L'exemple de la page d'accueil (KPIs du jour par e-mail) est le meilleur argument du site.
2. **L'infrastructure existe et tourne** : 39 datasets publics, des remote functions avec quotas par utilisateur, le chiffrement des secrets (`ENCRYPTED_SECRET`), un modèle d'e-mail propre.
3. **La marque et le référencement** : 761 étoiles, des articles cités, et surtout **une page par fonction**, chacune réponse à une recherche précise. C'est un actif de trafic qui ne s'use pas, même si le code vieillit.
4. **La crédibilité** : un projet open source connu dans l'écosystème BigQuery appuie l'activité de Responsable des Données Fractionné et les projets de BI Components.

## 5. Faiblesses, et ce qui ne va pas du tout

**Ce qui ne va pas du tout.**

1. **Des fonctions publiques cassées** (modèles Gemini retirés) et un ticket de bug sans réponse depuis presque un an. C'est le signal le plus nuisible : il touche les gens qui essaient.
2. **La promesse « sans installation » fait sortir les données du projet du client.** Une remote function publique envoie les lignes au Cloud Run d'Unytics. Pour `send_mail` sur un indicateur, c'est acceptable ; pour `ask_ai`, `deidentify`, `validate_address` ou `load_file` sur des données clients, aucune entreprise sérieuse ne devrait l'accepter, et le site ne le dit pas clairement.
3. **Le coût est porté par Unytics**, sans contrepartie : Cloud Run, SendGrid, appels d'API, IA. Les quotas limitent le risque, ils ne créent pas de revenu.

**Faiblesses.**

4. **Un seul mainteneur, en sommeil** : la page « Powered by the Community, 40+ contributors » ne correspond plus à la réalité de l'activité.
5. **Un message daté** : « 150+ fonctions », « SQL Data Stack : BigQuery, BigFunctions et dataform », un article Medium de 2023. Rien ne parle d'IA, d'agents ou de ce que BigQuery fait nativement depuis.
6. **Le catalogue est surtout fait de commodités** (60 % de transformations), que l'IA rend gratuites.
7. **BigQuery seulement**, ce qui limite le marché au moment où les équipes multiplient les moteurs (DuckDB, Snowflake).
8. **Aucune mesure d'usage visible** : on ne sait pas, d'ici, quelles fonctions sont appelées, par combien de projets, ni lesquelles ne le sont jamais.

## 6. L'axe neuf : BigFunctions × BI Components

### 6.1 L'idée

Une fonction BigQuery prend une **question** et produit un **rapport visuel hébergé**, aux chiffres exacts, que l'on peut **planifier et envoyer par e-mail** :

```sql
-- Chaque lundi à 8 h, dans une requête planifiée du projet de l'équipe
select bigfunctions.eu.send_report(
  'Ventes de la semaine par région, comparées à la même semaine l''an dernier, avec les 5 magasins qui décrochent',
  'mon-projet.ventes.commandes',          -- les tables autorisées
  'direction@entreprise.com'              -- les destinataires
)
```

Ce qui se passe :

1. **Un LLM écrit la page** en balises BI Components (`<score-card>`, `<bar-chart>`, `<data-table>`...) à partir de la question et du schéma des tables. Il n'écrit **aucun chiffre**.
2. **Les requêtes sont exécutées par BigQuery**, pas par le modèle. La page est **figée** : chaque réponse est enregistrée dans la page (c'est l'approche « enregistrer puis rejouer » de l'analyse [Dashboards figés](https://unytics.io/bi-components/todo/frozen-dashboards/) de BI Components, déjà en grande partie dans son dépôt).
3. **La page est hébergée** à une adresse non devinable, et **un e-mail part** avec un résumé et le lien (ou la version sans script, intégrée au courriel).
4. **La même requête, la semaine suivante, produit le même rapport** sur les nouvelles données : la structure est stable, seuls les chiffres changent.

### 6.2 Pourquoi c'est le bon axe

- **Il réutilise les deux projets** : l'infrastructure d'actions de BigFunctions (remote functions, quotas, secrets, e-mail) et le rendu de BI Components (balises écrites par un LLM, validateur, rendu figé, sortie sans script).
- **Il comble précisément les limites des assistants** (§2) : chiffres exacts parce qu'exécutés par le moteur, rapport visuel durable, destinataires sans compte, planification dans le projet de données, gouvernée comme n'importe quelle requête.
- **Il donne à BI Components un cas d'usage grand public et démontrable** en une ligne de SQL, alors que son cœur de cible (les moteurs de métriques maison) est difficile à montrer publiquement.
- **Il se monétise naturellement** (§8) : un rapport hébergé et envoyé chaque semaine a une valeur perçue, contrairement à `camel2snake`.

### 6.3 Les vraies difficultés (à regarder en face)

| Difficulté | Pourquoi c'est sérieux | Piste |
|---|---|---|
| **Accès aux données** | Une remote function publique tourne avec le compte de service d'Unytics : pour interroger les tables du client, il faudrait qu'il lui donne un accès en lecture | Deux modes : **(a) déployé dans le projet du client** (`bigfun deploy`, les données ne sortent pas) pour les entreprises ; **(b) public** limité aux résultats que la requête lui passe (agrégats déjà calculés), pour l'essai |
| **Où sont les données du rapport** | La page figée contient les réponses : si elle est hébergée par Unytics, des données du client sortent | Mode (a) : hébergement dans un bucket du client. Mode (b) : agrégats seulement, durée de vie limitée, avertissement explicite |
| **Qualité du rapport** | Un rapport « percutant » demande plus que des graphiques corrects : un angle, une comparaison, une alerte | Partir de **gabarits** (revue hebdomadaire, alertes de décrochage, suivi d'un lancement) que le LLM remplit, plutôt que d'une page blanche |
| **Coût par exécution** | Un appel de modèle par rapport et par semaine | Le modèle n'écrit la page qu'une fois ; les exécutions suivantes ne font que rejouer les requêtes et refiger |
| **Concurrence des assistants** | Claude et Gemini progressent vite sur les rapports planifiés | Rester sur ce qu'ils ne garantissent pas : chiffres du moteur, structure stable, vie dans le projet de données, destinataires sans compte |

### 6.4 Le prototype et son critère d'arrêt

- **Deux semaines.** Mode (b) seulement, sur un jeu de données public de BigQuery. Une fonction `send_report(question, tables, to)`, un gabarit (« revue hebdomadaire »), la page figée hébergée, l'e-mail.
- **Une démonstration publique** : la page d'accueil de BigFunctions montre le rapport reçu, avec le SQL en une ligne ; un article et un post LinkedIn.
- **Critère d'arrêt, écrit avant de commencer** : si, six semaines après la publication, moins de 20 projets ont appelé la fonction plus d'une fois, ou si aucune conversation commerciale n'en est sortie, on arrête et on garde la démonstration comme vitrine de BI Components.

## 7. Les axes possibles, comparés

| Axe | Effort | Potentiel | Risque | Avis |
|---|---|---|---|---|
| **A. Hygiène minimale** : réparer ou retirer le cassé, lint vert, tickets triés, message mis à jour | 2 à 3 jours, puis 1 jour par mois | Protège la marque et le trafic | Nul | **Oui, d'abord** |
| **B. Pont avec BI Components** : rapports figés planifiés | Prototype 2 semaines | Le seul axe différenciant ; nourrit BI Components | Moyen (accès aux données, concurrence des assistants) | **Oui, en test borné** |
| **C. Canal d'acquisition** : pages de fonctions orientées recherches, comparatifs, renvoi vers le conseil et BI Components | Quelques jours | Trafic entrant régulier | Faible | **Oui, en continu, à petite dose** |
| **D. Fonctions pour agents** : exposer le catalogue comme outils MCP pour les agents BigQuery | 1 à 2 semaines | Incertain : les agents écrivent eux-mêmes ces fonctions | Élevé | Non, sauf demande précise |
| **E. Relancer le catalogue et le framework** | Continu | Faible : marché pris par l'IA et le natif | Temps perdu | **Non** |
| **F. Archiver** | 1 jour | Libère du temps | Perte de la marque, des pages et de l'infrastructure | Non : l'hygiène minimale coûte moins que ce qu'on perdrait |

## 8. Monétisation et trafic entrant

**Monétisation, du plus réaliste au moins réaliste.**

1. **Le conseil, par le projet** (réaliste, existe déjà) : la page « Partner with us » propose support et développements. Elle convertira mieux si elle est reliée à une offre concrète : « nous mettons en place vos rapports hebdomadaires automatiques sur BigQuery » (axe B, mode déployé chez le client).
2. **Un palier payant sur les fonctions publiques coûteuses** (possible, petit) : quotas gratuits bas, clé d'API (déjà gérable avec `ENCRYPTED_SECRET`) pour des quotas plus hauts. Revenu probablement modeste ; surtout utile pour **ne plus payer seul** l'e-mail, l'IA et le Cloud Run.
3. **Les rapports hébergés** (axe B) : gratuit pour un rapport hebdomadaire, payant au-delà (fréquence, destinataires, marque blanche, hébergement chez le client). C'est la seule offre qui ressemble à un produit, et elle n'existe que si le prototype passe son critère.
4. **Places de marché** (Google Cloud Marketplace, partage BigQuery / Analytics Hub) : visibilité auprès des acheteurs Google Cloud ; démarche administrative lourde, à n'envisager que si l'axe B prend.
5. **Sponsoring** (GitHub Sponsors, programmes Google Cloud pour l'open source) : revenu faible, mais peut couvrir l'infrastructure.

**Trafic entrant.**

- **Les pages de fonctions sont le premier actif** : chaque page répond à une recherche du type « BigQuery + verbe » (send email, levenshtein, parse user agent, geocode). Il faut que chacune donne la réponse **sans BigFunctions aussi** (le SQL natif ou l'UDF à copier) puis propose la version en une ligne : c'est ce que les moteurs et les assistants récompensent aujourd'hui, et c'est honnête.
- **Une page « Rapport hebdomadaire automatique depuis BigQuery »** (axe B), avec la démonstration : c'est la page à pousser sur LinkedIn.
- **Les liens croisés** : unytics.io, le profil GitHub, BI Components et BigFunctions se renvoient l'un vers l'autre ; aujourd'hui le dépôt BigFunctions reçoit plus de visites de unytics.io que de Google.
- **Les fichiers pour agents** (`llms.txt`, comme sur BI Components) : les assistants qui écrivent du SQL BigQuery peuvent alors proposer les fonctions et le rapport planifié.

## 9. Faut-il y passer du temps ?

**Peu, et pas sur le catalogue.** BigFunctions ne mérite plus d'être un projet principal : la valeur d'une bibliothèque de fonctions s'est effondrée avec l'IA, et le framework ne résout plus un problème courant. En revanche, l'abandonner tout à fait détruirait une marque, du trafic et une infrastructure qui coûtent peu à garder en état.

**Ordre recommandé.** Le détail, fonction par fonction, est dans la [to-do de nettoyage](todo-nettoyage-2026-12.md).

1. **Mesurer (1 jour)** avant toute décision : les appels aux fonctions publiques (journaux Cloud Run et `INFORMATION_SCHEMA.JOBS` du projet `bigfunctions`), le nombre de projets appelants par fonction, le trafic des pages dans Plausible. Retirer ce qui n'est jamais appelé.
2. **Hygiène (2 à 3 jours)** : réparer ou retirer les fonctions IA cassées (et renvoyer vers `AI.GENERATE`, `AI.CLASSIFY`), lint vert, tickets de 2022 fermés avec une phrase, un avertissement clair sur les remote functions publiques et les données, un message d'accueil à jour.
3. **Prototype de l'axe B (2 semaines)**, publié avec la démonstration, et jugé sur son critère d'arrêt.
4. **Ensuite, 1 à 2 jours par mois** : pages de fonctions et liens croisés pour le trafic entrant, suivi des quotas et des coûts.

## 10. En résumé

| Question | Réponse |
|---|---|
| Le positionnement actuel est-il pertinent ? | Plus vraiment : une bibliothèque de fonctions à copier n'a plus de sens quand l'IA écrit chaque fonction en deux minutes et que BigQuery fait l'IA nativement. |
| Que reste-t-il de solide ? | La marque, les pages qui captent des recherches, et l'infrastructure « une ligne de SQL déclenche une action, sans rien installer ». |
| Qu'est-ce qui ne va pas du tout ? | Des fonctions publiques cassées, des données qui sortent du projet du client sans avertissement clair, des coûts portés seul. |
| Faut-il investir ? | Peu : hygiène et acquisition en continu, un seul pari borné. |
| Sur quel axe ? | Le pont avec BI Components : des rapports visuels, aux chiffres exacts, planifiés et envoyés depuis BigQuery. |
| Monétisation ? | D'abord le conseil ; ensuite, si le prototype prend, des rapports hébergés payants au-delà d'un palier gratuit. |
| Trafic entrant ? | Les pages de fonctions, réécrites pour donner aussi la réponse native, et une page vitrine du rapport planifié. |
