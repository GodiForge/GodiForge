<div align="center">
  <h1>Mikaël Godinho — Data Engineer</h1>
  <p>
    <strong>Pipelines Data, Architectures Cloud &amp; Industrialisation IA (RAG)</strong>
  </p>
  <p>
    <a href="https://github.com/GodiForge"><img src="https://img.shields.io/badge/GitHub-GodiForge-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
    <a href="https://www.linkedin.com/in/mikael-godinho/"><img src="https://img.shields.io/badge/LinkedIn-Mikaël_Godinho-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="mailto:mikael.godinho@gmail.com"><img src="https://img.shields.io/badge/Email-mikael.godinho@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  </p>
  <p><em>13 projets Data Engineer réalisés · Tours / Centre-Val de Loire</em></p>
</div>

---

## À propos

Certifié **Data Engineer (Niveau 7 / Bac+5 — Expert en ingénierie et science des données)**, je conçois des pipelines ETL/ELT, des architectures Cloud scalables et des solutions IA/RAG prêtes pour la production.

Mon parcours s'appuie sur une base technique de **plus de 15 ans dans l'énergie et l'industrie** (BTS Électrotechnique, BTS Réseaux & Télécoms), qui m'a donné une culture concrète de la **fiabilité**, de la **qualité de données** (Smart Grids, SIG, ingénierie nucléaire) et du dialogue avec les métiers.

---

## Projets phares — Parcours Data Engineer

### 1. IA / RAG & Machine Learning — *Puls-Events & Seattle Energy* (P13, P11 & P06)
* **[P13 — Puls-Events MVP (Design, Cloud & FinOps)](https://github.com/GodiForge/p13_systeme_ia_du_poc_au_mvp_et_portfolio_data_engineer)** : passage à l'échelle nationale (`46 588` événements actifs au 17/12/2026) — architecture **GCP Cloud Run**, **Qdrant Cloud (`eu-west`)**, mémoire **Redis** (10 tours + cache exact 15 min), reranker **`BAAI/bge-reranker-v2-m3`**, agent web **`smolagents` + Serper** en fallback, observabilité **Langfuse**, RGPD (*opt-in*, TTL 30 j, pseudonymisation SHA-256 + sel 90 j), pilotage `MoSCoW` (`26,0 j/h` dev sur `36,0 j`) et chiffrage FinOps (**`3 450 €` Build / `~198 €/mois` OPEX**, `~1 000 €/mois` à ×10).
* **[P11 — Puls-Events POC RAG](https://github.com/GodiForge/p11-puls-events-rag)** : assistant culturel RAG local (`Python 3.12`, `LangChain`, `Mistral AI`, `Faiss`, `Streamlit`) sur `1 496` événements (`2 020` chunks `1 024D`) — **`6/6` tests `pytest`**, ciblage ville Top-5 **`100 %` (`10/10`)**, latence moyenne **`2,06 s`**, coût API `< 0,15 €` et scores **Ragas** de `0,8309` (*Faithfulness*), `0,8113` (*Answer Relevancy*), `0,8750` (*Context Recall*) et `0,9238` (*Answer Similarity*).
* **[P06 — Seattle Energy](https://github.com/GodiForge/p06-predict-conso-seattle-energy)** : *feature engineering*, régression supervisée (`Scikit-learn`) pour la consommation énergétique de bâtiments et exposition via **API REST**.

### 2. Orchestration, Streaming & Cloud — *InduTech, Bottleneck & Sport Data* (P09, P10 & P12)
* **[P09 — InduTech Tickets POC](https://github.com/GodiForge/p09-indutech-tickets-poc)** : architecture Cloud, traitement distribué (`Apache Spark`, `Databricks`) et flux temps réel (`Redpanda`).
* **[P10 — Bottleneck Pipeline](https://github.com/GodiForge/p10-bottleneck-kestra-pipeline)** & **[P12 — Sport Data Solution](https://github.com/GodiForge/p12-sport-data-solution-poc)** : orchestration automatisée de workflows (`Kestra`), analytique rapide (`DuckDB`, `Databricks`), optimisation SQL, tests pré-production et suivi continu des flux.

### 3. SQL, Modélisation & NoSQL Conteneurisé — *Laplace Immo, Medical & Airbnb* (P03, P05, P07 & P08)
* **[P03 — Laplace Immo](https://github.com/GodiForge/p03-creation-bdd-sql-laplace-immo)** : modélisation `MCD/MLD/MPD`, base relationnelle `3NF` sur données foncières (DVF) et requêtage avancé (`CTE`, *Window Functions*).
* **[P05 — Medical Data](https://github.com/GodiForge/p05-medical-data-to-mongodb)**, **[P07 — Airbnb](https://github.com/GodiForge/p07-nos-cites-airbnb-mongodb)** & **[P08 — Green & Coop](https://github.com/GodiForge/p08_green-and-coop)** : ingestion multi-sources (`Airbyte`), migrations `MongoDB`, agrégations volumétriques, conteneurisation `Docker`, contrôle d'accès `RBAC` et plans de tests.

---

## Les 13 projets du parcours Data Engineer

| Projet (Dépôt GitHub) | Réalisation & Résultats clés | Outils & Technologies | Compétences & Valeur ajoutée |
| :--- | :--- | :--- | :--- |
| **[P01 — Découverte & Cadrage](https://github.com/GodiForge/p01_decouverte_formation_data_engineer)** | Trajectoire *Data Qualiticien → Data Engineer*, cartographie des compétences et planification agile des 13 projets. | `Git`, `GitHub`, `Markdown`, `Notion / Outline` | Cadrage de parcours, priorisation et structuration documentaire. |
| **[P02 — Systèmes Éducatifs](https://github.com/GodiForge/p02-analyse-donnees-systemes-educatifs)** | Nettoyage et analyse statistique des données Banque Mondiale pour cibler les pays prioritaires d'une EdTech. | `Python`, `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `uv` | Qualité de données, statistiques descriptives et dataviz décisionnelle. |
| **[P03 — Laplace Immo](https://github.com/GodiForge/p03-creation-bdd-sql-laplace-immo)** | Modélisation (`MCD/MLD/MPD`), BDD relationnelle `3NF` (DVF) et analyse des prix au m². | `SQL`, `UML`, `SGBDR`, `CTE`, `Window Functions` | Architecture relationnelle, intégrité et requêtage SQL avancé. |
| **[P04 — SuperSmartMarket](https://github.com/GodiForge/p04-audit-cube-olap-supersmartmarket)** | Audit qualité d'un environnement BI / cube OLAP : détection d'anomalies et plan de remédiation. | `OLAP / BI`, `SQL`, `Data Quality`, `Gouvernance` | Audit d'architecture data et appui stratégique métier. |
| **[P05 — Medical Data to MongoDB](https://github.com/GodiForge/p05-medical-data-to-mongodb)** | Pipeline automatisé de nettoyage/migration vers MongoDB conteneurisé et sécurisé par rôles. | `Python`, `MongoDB`, `Docker`, `NoSQL`, `RBAC` | Conteneurisation de flux, sécurité RBAC et runbook. |
| **[P06 — Seattle Energy](https://github.com/GodiForge/p06-predict-conso-seattle-energy)** | *Feature engineering* et régression supervisée pour prédire la consommation énergétique, exposée via API. | `Python`, `Scikit-learn`, `Pandas`, `API REST`, `Git` | Modélisation ML supervisée, évaluation et exposition API. |
| **[P07 — Nos Cités Airbnb](https://github.com/GodiForge/p07-nos-cites-airbnb-mongodb)** | Modélisation documentaire et pipelines d'agrégation NoSQL sur de grands volumes Airbnb. | `Python`, `MongoDB`, `Aggregation Framework` | Architecture NoSQL et requêtage analytique massif. |
| **[P08 — Green & Coop](https://github.com/GodiForge/p08_green-and-coop)** | Déploiement et validation par plans de tests d'une infrastructure complète de collecte multi-sources. | `Python`, `Airbyte`, `Docker`, `MongoDB`, `Tests` | Intégration data de bout en bout et gouvernance. |
| **[P09 — InduTech Tickets POC](https://github.com/GodiForge/p09-indutech-tickets-poc)** | Architecture Cloud et traitement distribué / temps réel pour le suivi de tickets techniques. | `Cloud`, `Apache Spark`, `Redpanda`, `Databricks` | Streaming temps réel, calcul distribué et architecture Cloud. |
| **[P10 — Bottleneck Pipeline](https://github.com/GodiForge/p10-bottleneck-kestra-pipeline)** | Pipeline analytique automatisé avec transformations rapides et tests pré-production. | `Kestra`, `DuckDB`, `Python`, `SQL`, `Tests auto.` | Orchestration de DAGs, analytique performante et CI/CD. |
| **[P11 — Puls-Events POC RAG](https://github.com/GodiForge/p11-puls-events-rag)** | Chatbot RAG Open Agenda (`1 496` év., `2 020` chunks) : Hit Rate@5 `100 %`, `6/6` pytest, Ragas `0,81–0,92`, `2,06 s`. | `Python 3.12`, `LangChain`, `Mistral AI`, `Faiss`, `Ragas`, `Streamlit` | Pipeline RAG complet, embeddings `1 024D`, réduction des hallucinations et éval. LLM. |
| **[P12 — Sport Data Solution](https://github.com/GodiForge/p12-sport-data-solution-poc)** | Automatisation des pipelines d'une plateforme sportive, optimisation SQL et suivi des flux. | `Kestra`, `Databricks`, `SQL`, `Python`, `Monitoring` | Pilotage d'infrastructure data et qualité continue. |
| **[P13 — Puls-Events MVP & Portfolio](https://github.com/GodiForge/p13_systeme_ia_du_poc_au_mvp_et_portfolio_data_engineer)** | Design & pilotage POC → MVP (`< 2 s` p50, Redis, `smolagents`, RGPD) : `3 450 €` Build / `~198 €/mois` OPEX. | `GCP Cloud Run`, `Qdrant Cloud`, `Mistral AI`, `Redis`, `FastAPI`, `Langfuse` | Architecture IA scalable, cadrage `MoSCoW`, risques et FinOps. |

---

## Stack technique

| Domaine | Technologies & Pratiques |
| :--- | :--- |
| **Ingénierie & Orchestration** | `Python`, `Pandas`, `PyArrow`, `NumPy`, `Parquet`, `Kestra`, `Airbyte`, `Apache Spark`, `Redpanda/Kafka`, `DuckDB`, `Databricks` |
| **Bases de données & Modélisation** | `SQL` (`MCD/MLD/MPD`, `3NF`, `CTE`, *Window Functions*), `MongoDB` (agrégations, `RBAC`), `Qdrant Cloud`, `Faiss`, SIG / bases patrimoniales |
| **IA, NLP & Machine Learning** | RAG, `LangChain`, `Mistral AI`, `smolagents`, `Ragas`, `Scikit-learn`, `FastAPI`, `Streamlit` |
| **Cloud, DevOps & Sécurité** | `GCP` (`Cloud Run`, `Memorystore Redis`, `GCS`, `Secret Manager`), `Docker`, `Git`, `GitHub Actions`, `pytest`, `JWT`, `RGPD`, `Linux`, `Proxmox VE` |
| **Pilotage, BI & FinOps** | `Power BI`, `OLAP`, *Data Quality*, Agile (`MoSCoW`, risques), chiffrage `BUILD` / `OPEX` |

---

## Parcours antérieur & Labo personnel (en bref)

* **Énergie, Smart Grids & Data Quality (+15 ans)** : suivi des chaînes communicantes (compteurs intelligents), pipelines `Python`/`Parquet` et tableaux de bord `Power BI` en **ingénierie nucléaire**, animation de revues de performance.
* **Cartographie patrimoniale & Prestataires** : administration de bases réseaux électriques (vectoriel / transition raster) et pilotage qualité/financier de cabinets de géomètres-topographes.
* **Terrain & Relation métier** : diagnostic technique sur site, métrologie de précision, pédagogie et gestion de situations sensibles.
* **Homelab** : administration `Proxmox VE` (VM Linux/Windows, backups), vidéosurveillance IP (`RTSP`, segmentation réseau, `VPN`) et bancs d'essai `Docker` / Python en auto-hébergement.

---

## Bilan du parcours Data Engineer

* **Ce qui m'anime :** bâtir des architectures propres et des flux ETL fiables, sécuriser la qualité de la donnée à la source et traduire des besoins métier concrets en solutions utiles.
* **Principaux défis relevés :** passer de l'infrastructure physique/virtualisée au **Cloud serverless et managé** (`Cloud Run`, `Spark`, `Databricks`, culture **FinOps**) et systématiser la rigueur logicielle (`pytest`, `Ragas`, `Git`).

---

## Contact

* **LinkedIn :** [linkedin.com/in/mikael-godinho](https://www.linkedin.com/in/mikael-godinho/)
* **Email :** [mikael.godinho@gmail.com](mailto:mikael.godinho@gmail.com)
* **Localisation :** Tours / Région Centre-Val de Loire
