<div align="center">
  <h1>Mikaël Godinho (GodiForge) — Data Engineer</h1>
  <p>
    <strong>De la qualité et de la modélisation des données à l'industrialisation de pipelines Data & IA</strong>
  </p>
  <p>
    <a href="https://github.com/GodiForge"><img src="https://img.shields.io/badge/GitHub-GodiForge-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
    <a href="https://www.linkedin.com/in/mikael-godinho/"><img src="https://img.shields.io/badge/LinkedIn-Mikaël_Godinho-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="mailto:mikael.godinho@gmail.com"><img src="https://img.shields.io/badge/Email-mikael.godinho@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  </p>
</div>

---

### À propos — Un profil hybride Terrain, Qualité & Ingénierie Data

Fort de plus de **15 ans d'expérience dans le secteur de l'énergie et de l'industrie**, mon parcours s'est construit au plus près des infrastructures techniques avant d'évoluer vers l'administration de bases de données patrimoniales, le pilotage de la performance opérationnelle et la **Data Quality en ingénierie nucléaire sur projets transverses**.

Mon socle technique associe une double formation initiale en **Électrotechnique (BTS Électrotechnique)** et en **Réseaux & Télécommunications (BTS Réseaux & Télécoms)**, complétée par la certification **Data Engineer (Niveau 7 / Bac+5 — Expert en ingénierie et science des données)**. Cette combinaison — maîtrise des systèmes industriels, des réseaux et de la donnée métier — me permet de concevoir des pipelines et architectures Data/IA fiables, sécurisés et alignés sur les enjeux opérationnels.

---

### Expertises Opérationnelles & Savoir-être (Énergie & Industrie)

Ce qui distingue mon approche de Data Engineer : une compréhension concrète du cycle de vie de la donnée, depuis sa production sur les réseaux et équipements industriels jusqu'au pilotage stratégique.

* **Smart Grids, Chaînes Communicantes & Data Quality (Énergie & Ingénierie Nucléaire) :**
  * Suivi de la **transmission de données et du fonctionnement des chaînes communicantes (compteurs communicants et réseaux intelligents / Smart Grids)** ainsi que des indicateurs réglementaires de qualité de service.
  * **Gouvernance & ETL :** conception de pipelines de qualification (`Python`, `Parquet`) et pilotage de tableaux de bord **Power BI** pour fiabiliser les données sur des projets transverses en **ingénierie nucléaire**.
  * **Animation transversale :** conduite de revues mensuelles de performance auprès des responsables de service (segments particuliers, professionnels et entreprises).
* **Cartographie Patrimoniale & Pilotage de Prestataires (Distribution d'Électricité) :**
  * Administration et fiabilisation de bases de données patrimoniales sur des **réseaux de distribution d'électricité à différentes échelles**, gestion de **plans vectoriels** et **préparation à la transition vers le format raster**.
  * **Gestion de prestataires externes :** pilotage de cabinets de **géomètres-topographes** (passation des commandes, contrôle qualité des livrables cartographiques, évaluations et suivi financier).
* **Diagnostic Terrain, Relation Usagers & Savoir-être :**
  * Interventions directes sur site et chez les clients particuliers et professionnels (mise en service, diagnostic sur organes d'alimentation, dépannage) ainsi qu'expérience en métrologie et contrôle qualité en environnement industriel de haute précision.
  * **Savoir-être éprouvé :** écoute active, pédagogie technique auprès d'interlocuteurs non spécialistes, sang-froid et **gestion de litiges** en situation sensible.

---

### Compétences Clés

* **Ingénierie & Orchestration Data :** Conception de pipelines ETL/ELT automatisés, format columnaire (`Parquet`), traitement distribué et temps réel (`Python`, `Pandas`, `PyArrow`, `NumPy`, `Kestra`, `Airbyte`, `Apache Spark`, `Redpanda/Kafka`, `DuckDB`, `Databricks`).
* **Bases de Données & Modélisation :** Architecture relationnelle (`SQL`, modélisation `MCD/MLD/MPD`, normalisation `3NF`, `CTE`, fonctions de fenêtrage), bases NoSQL orientées documents (`MongoDB`, pipelines d'agrégation, `RBAC`), bases patrimoniales/SIG et bases vectorielles (`Qdrant`, `Faiss`).
* **IA, NLP & Machine Learning :** Systèmes **RAG** (*Retrieval-Augmented Generation*), agents IA (`smolagents`), orchestration LLM (`LangChain`, `Mistral AI`), évaluation quantitative (`Ragas`), apprentissage supervisé (`Scikit-learn`) et exposition via API (`FastAPI`, `Streamlit`).
* **Cloud, DevOps, Réseaux & Virtualisation :** Architectures Cloud (`GCP Cloud Run`, `Redis`), conteneurisation (`Docker`, `Docker Compose`), intégration continue et tests automatisés (`Git`, `GitHub Actions`, `pytest`), conformité **RGPD**, contrôle d'accès (`JWT`, `RBAC`) et administration systèmes/réseaux (`Linux`, `Proxmox VE`, `VMware`, `VPN`, `TCP/IP`).
* **Pilotage, BI & Gouvernance :** Audit d'environnements décisionnels (`OLAP`), pilotage de la qualité des données et d'indicateurs de performance (`Power BI`), gestion de projet Agile (`MoSCoW`, analyse des risques), suivi de prestataires et approche **FinOps** (chiffrage `BUILD` et `OPEX`).

---

### Projets Phares

#### 1. Intelligence Artificielle (RAG) & Machine Learning Supervisé — *Puls-Events & Seattle Energy* (P06, P11 & P13)
* **Chatbot RAG Culturel — Du POC au MVP Scalable (*Puls-Events* — P11 & P13) :**
  * **POC (P11) :** Collecte filtrée sur OpenDataSoft, nettoyage HTML, découpage en `2 020` chunks (`1 496` événements propres), indexation `Faiss` avec `mistral-embed` (`1 024D`), validation de `6/6` tests `pytest`, **100 %** de réussite sur le ciblage ville Top-5, scores `Ragas` entre **0,81 et 0,92** et latence moyenne de **2,06 s**.
  * **MVP & Pilotage (P13) :** Conception de l'architecture cible scalable (`GCP Cloud Run`, `Qdrant HNSW`, `Redis` pour la mémoire de session 10 tours et le cache), pré-filtrage géographique natif, recherche web temps réel via `smolagents`, observabilité `Langfuse`, conformité RGPD et chiffrage FinOps (`3 450 €` Build / `~195 €/mois` OPEX).
* **Modélisation Prédictive & Exposition API (*Seattle Energy* — P06) :**
  * Préparation des données, *feature engineering*, entraînement et comparaison d'algorithmes de régression supervisée (`Scikit-learn`) pour anticiper la consommation énergétique et les émissions de bâtiments, avec exposition des prédictions via **API REST**.

#### 2. Orchestration & Automatisation de Flux Data — *Bottleneck & Sport Data* (P10 & P12)
* **Contexte :** Fiabiliser, ordonnancer et superviser les flux de données critiques d'entreprises tech et sportives.
* **Réalisations clés :** Création de workflows automatisés avec `Kestra`, traitement analytique haute performance sous `DuckDB` et `Databricks`, paramétrage des pipelines, contrôle continu de l'intégration des données et mise en place de tests de validation avant mise en production.

#### 3. Pipelines NoSQL Conteneurisés & Sécurisés — *Données Médicales & Airbnb* (P05, P07 & P08)
* **Contexte :** Concevoir des infrastructures de stockage flexibles capables d'absorber et de sécuriser des données massives ou sensibles.
* **Réalisations clés :** Automatisation du nettoyage et de la migration vers `MongoDB`, conteneurisation complète avec `Docker`, implémentation de politiques de sécurité par rôles (`RBAC`), intégration via `Airbyte` et rédaction de la documentation technique d'exploitation.

---

### Labo Personnel & Projets Techniques (Homelab)

Par passion pour l'infrastructure, les réseaux et l'automatisation, j'entretiens un environnement personnel dédié à l'expérimentation système et data :

* **Virtualisation & Administration `Proxmox VE` :** déploiement et maintenance d'un hyperviseur sous Debian/Proxmox hébergeant des machines virtuelles (Linux/Windows) et conteneurs isolés, gestion du stockage, des mises à jour système et des sauvegardes.
* **Architecture de Vidéosurveillance IP :** mise en place et administration d'une infrastructure locale de vidéosurveillance (gestion de flux caméra IP / RTSP, rétention sécurisée des enregistrements, segmentation réseau et accès distant chiffré via VPN).
* **Self-Hosting & Bancs d'essai Data/IA :** déploiement de services conteneurisés (`Docker`), scripts d'automatisation Python/Bash et tests d'outils data open source en environnement local avant passage sur le Cloud.

---

### Récapitulatif des 13 Projets — Parcours Data Engineer

| Projet | Ce que j'ai réalisé | Outils & Technologies | Compétences acquises |
| :--- | :--- | :--- | :--- |
| **[P01 — Découverte & Cadrage](https://github.com/GodiForge/p01_decouverte_formation_data_engineer)** | Définition de la trajectoire d'évolution *Data Qualiticien → Data Engineer*, planification agile des 13 projets et mise en place de l'environnement collaboratif. | `Git`, `GitHub`, `Trello`, `IA générative`, `Méthode Agile` | Cadrage de projet, gestion du temps et des priorités, structuration d'un environnement de travail professionnel. |
| **[P02 — Systèmes Éducatifs](https://github.com/GodiForge/p02-analyse-donnees-systemes-educatifs)** | Nettoyage, filtrage et analyse statistique des données de la Banque Mondiale pour identifier les pays prioritaires d'une EdTech. | `Python`, `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `uv` | Nettoyage d'anomalies sur données brutes, analyse statistique descriptive et visualisation décisionnelle. |
| **[P03 — Laplace Immo](https://github.com/GodiForge/p03-creation-bdd-sql-laplace-immo)** | Modélisation (`MCD/MLD/MPD`), création d'une base relationnelle normalisée (`3NF`) sur les données foncières (DVF) et requêtage analytique. | `SQL`, `UML`, `SGBDR`, `CTE`, `Window Functions` | Conception de bases relationnelles, intégrité référentielle et écriture de requêtes SQL complexes. |
| **[P04 — SuperSmartMarket](https://github.com/GodiForge/p04-audit-cube-olap-supersmartmarket)** | Rétro-ingénierie et audit qualité d'un environnement décisionnel et d'un cube OLAP : détection d'anomalies et plan de remédiation. | `OLAP / BI`, `SQL`, `Data Quality`, `Gouvernance` | Audit d'architecture data, analyse des risques projet et appui stratégique à la prise de décision. |
| **[P05 — Medical Data to MongoDB](https://github.com/GodiForge/p05-medical-data-to-mongodb)** | Pipeline automatisé de nettoyage et migration de données médicales vers MongoDB, conteneurisé avec Docker et sécurisé par rôles. | `Python`, `MongoDB`, `Docker`, `NoSQL`, `RBAC` | Conteneurisation de flux data, mise en place de l'authentification/RBAC et documentation d'exploitation. |
| **[P06 — Seattle Energy](https://github.com/GodiForge/p06-predict-conso-seattle-energy)** | Préparation des données et entraînement de modèles supervisés pour prédire la consommation énergétique des bâtiments de Seattle. | `Python`, `Scikit-learn`, `Pandas`, `API REST`, `Git/GitHub` | Feature engineering, entraînement/évaluation de modèles ML et exposition des résultats via API. |
| **[P07 — Nos Cités Airbnb](https://github.com/GodiForge/p07-nos-cites-airbnb-mongodb)** | Conception, alimentation et analyse par pipelines d'agrégation d'une base NoSQL sur de grands volumes de données Airbnb. | `Python`, `MongoDB`, `Aggregation Framework`, `NoSQL` | Modélisation documentaire et requêtage sur données massives et architecture de stockage NoSQL. |
| **[P08 — Green & Coop](https://github.com/GodiForge/p08_green-and-coop)** | Déploiement, paramétrage et validation par tests d'une infrastructure complète de collecte, gouvernance et stockage de données. | `Python`, `Airbyte`, `Docker`, `MongoDB`, `Tests`, `Gouvernance` | Construction d'un système complexe de gestion de données de bout en bout et exécution de plans de tests. |
| **[P09 — InduTech Tickets POC](https://github.com/GodiForge/p09-indutech-tickets-poc)** | Modélisation d'une infrastructure Cloud et traitement de flux temps réel / distribués pour le suivi de tickets techniques. | `Cloud`, `Apache Spark`, `Redpanda`, `Databricks`, `Python` | Architecture Cloud scalable, traitement distribué (Spark), streaming temps réel et intégration au SI. |
| **[P10 — Bottleneck Pipeline](https://github.com/GodiForge/p10-bottleneck-kestra-pipeline)** | Création et ordonnancement automatisé d'un pipeline de flux de données avec transformations analytiques et tests de validation. | `Kestra`, `DuckDB`, `Python`, `SQL`, `Tests automatisés` | Orchestration de workflows (DAGs), manipulation rapide avec DuckDB et validation avant mise en prod. |
| **[P11 — Puls-Events POC RAG](https://github.com/GodiForge/p11-puls-events-rag)** | Développement d'un assistant culturel RAG sur Open Agenda (`1 496` événements, `2 020` chunks) avec évaluation Ragas et interface Streamlit. | `Python 3.12`, `LangChain`, `Mistral AI`, `Faiss`, `Ragas`, `pytest`, `Streamlit` | Conception d'un pipeline RAG complet, embeddings, lutte contre les hallucinations et évaluation LLM. |
| **[P12 — Sport Data Solution](https://github.com/GodiForge/p12-sport-data-solution-poc)** | Pilotage et automatisation de l'infrastructure data d'une plateforme sportive : ajustement des requêtes et suivi continu des flux. | `Kestra`, `Databricks`, `SQL`, `Python`, `Data Monitoring` | Gestion d'un projet d'infrastructure, optimisation des pipelines et contrôle continu de l'intégration. |
| **[P13 — Puls-Events MVP & Portfolio](https://github.com/GodiForge/p13_systeme_ia_du_poc_au_mvp_et_portfolio_data_engineer)** | Étude de design et pilotage du passage du POC au MVP scalable : architecture GCP/Qdrant, mémoire Redis, `smolagents`, RGPD et FinOps. | `GCP Cloud Run`, `Qdrant`, `Mistral AI`, `smolagents`, `Redis`, `FastAPI`, `Langfuse` | Architecture IA scalable, cadrage produit (`MoSCoW`, risques, planning), chiffrage `Build/OPEX` et posture conseil. |

---

### Retour d'expérience : Ce qui me passionne & Les défis relevés

* **Ce que j'aime particulièrement :**
  * **Concevoir des architectures de données propres et pérennes :** modéliser des bases relationnelles (`SQL`), patrimoniales ou orientées documents (`MongoDB`) et structurer des flux `ETL` automatisés et fiables.
  * **Garantir la qualité et la gouvernance de la donnée :** auditer les sources, éliminer les anomalies en amont (héritage de mon expertise en *Data Quality* et *Bases de Données Patrimoniales*) et rendre les données directement exploitables par les métiers.
  * **Fédérer le terrain et la technique :** traduire des besoins opérationnels concrets en solutions data robustes, en maintenant une communication claire avec les utilisateurs, prestataires et décideurs.
* **Ce qui m'a le plus challengé (et fait progresser) :**
  * **Le basculement de l'infrastructure physique vers le Cloud 100 % managé :** habitué aux serveurs physiques, à la virtualisation (`Proxmox`, `VMware`) et aux réseaux locaux, l'adoption des architectures serverless (`Cloud Run`), des pipelines distribués (`Spark`, `Databricks`) et du pilotage financier **FinOps** a représenté un changement de paradigme stimulant, désormais pleinement intégré.
  * **La rigueur de l'ingénierie logicielle collaborative :** l'intégration systématique des tests unitaires (`pytest`), des évaluations automatisées (`Ragas`) et des workflows `Git` a transformé ma manière de livrer du code en production.

---

### Échanger & Collaborer

Passionné par l'ingénierie des données, les infrastructures et l'industrialisation des solutions IA, je reste disponible pour échanger autour de retours d'expérience techniques ou de projets Data :

* **LinkedIn :** [linkedin.com/in/mikael-godinho](https://www.linkedin.com/in/mikael-godinho/)
* **Email :** [mikael.godinho@gmail.com](mailto:mikael.godinho@gmail.com)
* **Localisation :** Tours / Région Centre-Val de Loire
