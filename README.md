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

Fort de plus de **12 ans d'expérience dans le secteur de l'énergie (EDF, Enedis)** — de l'administration de bases de données patrimoniales et réseaux au pilotage de la qualité des données (**Data Qualiticien** sur le projet EPR2) — j'ai consolidé mon expertise par la certification **Data Engineer (Niveau 7 / Bac+5 — Expert en ingénierie et science des données)**[cite: 55, 60].

Mon socle initial en **réseaux informatiques et systèmes (Linux, virtualisation, sécurité)** couplé à ma culture de la **Data Quality** me permet de concevoir des architectures de données fiables, sécurisées, automatisées et orientées valeur métier[cite: 55, 57].

---

### Compétences Clés

* **Ingénierie & Orchestration Data :** Conception de pipelines ETL/ELT automatisés, traitement distribué et temps réel (`Python`, `Pandas`, `NumPy`, `Kestra`, `Airbyte`, `Apache Spark`, `Redpanda/Kafka`, `DuckDB`, `Databricks`)[cite: 61, 80, 81, 82, 83].
* **Bases de Données & Modélisation :** Architecture relationnelle (`SQL`, modélisation `MCD/MLD/MPD`, normalisation `3NF`, `CTE`, fonctions de fenêtrage), bases NoSQL orientées documents (`MongoDB`, pipelines d'agrégation, `RBAC`) et bases vectorielles (`Qdrant`, `Faiss`)[cite: 72, 78, 84].
* **IA, NLP & Machine Learning :** Systèmes **RAG** (*Retrieval-Augmented Generation*), agents IA (`smolagents`), orchestration LLM (`LangChain`, `Mistral AI`), évaluation quantitative (`Ragas`), apprentissage supervisé (`Scikit-learn`) et exposition via API (`FastAPI`, `Streamlit`)[cite: 76, 84, 98].
* **Cloud, DevOps & Sécurité :** Architectures Cloud (`GCP Cloud Run`, `Redis`), conteneurisation (`Docker`, `Docker Compose`), intégration continue et tests automatisés (`Git`, `GitHub Actions`, `pytest`), conformité **RGPD** et contrôle d'accès (`JWT`, `RBAC`)[cite: 75, 76, 81].
* **Pilotage, BI & Gouvernance :** Audit d'environnements décisionnels (`OLAP`), pilotage d'indicateurs (`Power BI`), gestion de projet Agile (`MoSCoW`, analyse des risques) et approche **FinOps** (chiffrage `BUILD` et `OPEX`)[cite: 55, 73, 98].

---

### Projets Phares

#### 1. Du POC au MVP Scalable : Chatbot Culturel RAG — *Puls-Events* (P11 & P13)
* **Contexte :** Industrialiser un prototype local de recommandation d'événements culturels (Open Agenda) en un service API REST prêt pour la production nationale[cite: 98].
* **Réalisations clés :**
  * **POC (P11) :** Collecte filtrée sur OpenDataSoft, nettoyage HTML, découpage en `2 020` chunks (`1 496` événements propres), indexation `Faiss` avec `mistral-embed` (`1 024D`), validation de `6/6` tests `pytest`, **100 %** de réussite sur le ciblage ville Top-5, scores `Ragas` entre **0,81 et 0,92** et latence moyenne de **2,06 s**.
  * **MVP & Pilotage (P13) :** Conception de l'architecture cible scalable (`GCP Cloud Run`, `Qdrant HNSW`, `Redis` pour la mémoire de session 10 tours et le cache), pré-filtrage géographique natif, recherche web temps réel via `smolagents`, observabilité `Langfuse`, conformité RGPD et chiffrage FinOps (`3 450 €` Build / `~195 €/mois` OPEX).

#### 2. Orchestration & Automatisation de Flux Data — *Bottleneck & Sport Data* (P10 & P12)
* **Contexte :** Fiabiliser, ordonnancer et superviser les flux de données critiques d'entreprises tech et sportives[cite: 83, 85].
* **Réalisations clés :** Création de workflows automatisés avec `Kestra`, traitement analytique haute performance sous `DuckDB` et `Databricks`, paramétrage des pipelines, contrôle continu de l'intégration des données et mise en place de tests de validation avant mise en production[cite: 83, 85, 86].

#### 3. Pipelines NoSQL Conteneurisés & Sécurisés — *Données Médicales & Airbnb* (P05, P07 & P08)
* **Contexte :** Concevoir des infrastructures de stockage flexibles capables d'absorber et de sécuriser des données massives ou sensibles[cite: 75, 78, 79].
* **Réalisations clés :** Automatisation du nettoyage et de la migration vers `MongoDB`, conteneurisation complète avec `Docker`, implémentation de politiques de sécurité par rôles (`RBAC`), intégration via `Airbyte` et rédaction de la documentation technique d'exploitation[cite: 75, 79, 80].

---

### Récapitulatif des 13 Projets — Parcours Data Engineer

| Projet | Ce que j'ai réalisé | Outils & Technologies | Compétences acquises |
| :--- | :--- | :--- | :--- |
| **[P01 — Découverte & Cadrage](https://github.com/GodiForge/p01_decouverte_formation_data_engineer)** | Définition de la stratégie de transition *Data Qualiticien → Data Engineer*, planification agile des 13 projets et mise en place de l'environnement de travail collaboratif[cite: 56, 58, 59, 68]. | `Git`, `GitHub`, `Trello`, `IA générative`, `Méthode Agile`[cite: 59, 69] | Cadrage de projet, gestion du temps et des priorités, structuration d'un espace de travail professionnel[cite: 58, 68]. |
| **[P02 — Systèmes Éducatifs](https://github.com/GodiForge/p02-analyse-donnees-systemes-educatifs)** | Nettoyage, filtrage et analyse statistique des données de la Banque Mondiale pour identifier les pays prioritaires d'une EdTech[cite: 70, 71]. | `Python`, `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `uv`[cite: 70, 71] | Nettoyage d'anomalies sur données brutes, analyse statistique descriptive et visualisation décisionnelle[cite: 70, 71]. |
| **[P03 — Laplace Immo](https://github.com/GodiForge/p03-creation-bdd-sql-laplace-immo)** | Modélisation (`MCD/MLD/MPD`), création d'une base relationnelle normalisée (`3NF`) sur les données foncières (DVF) et requêtage analytique[cite: 72]. | `SQL`, `UML`, `SGBDR`, `CTE`, `Window Functions`[cite: 72] | Conception de bases relationnelles, intégrité référentielle et écriture de requêtes SQL complexes[cite: 72]. |
| **[P04 — SuperSmartMarket](https://github.com/GodiForge/p04-audit-cube-olap-supersmartmarket)** | Rétro-ingénierie et audit qualité d'un environnement décisionnel et d'un cube OLAP : détection d'anomalies et plan de remédiation[cite: 73]. | `OLAP / BI`, `SQL`, `Data Quality`, `Gouvernance`[cite: 73] | Audit d'architecture data, analyse des risques projet et appui stratégique à la prise de décision[cite: 73]. |
| **[P05 — Medical Data to MongoDB](https://github.com/GodiForge/p05-medical-data-to-mongodb)** | Pipeline automatisé de nettoyage et migration de données médicales vers MongoDB, conteneurisé avec Docker et sécurisé par rôles. | `Python`, `MongoDB`, `Docker`, `NoSQL`, `RBAC` | Conteneurisation de flux data, mise en place de l'authentification/RBAC et documentation d'exploitation[cite: 75]. |
| **[P06 — Seattle Energy](https://github.com/GodiForge/p06-predict-conso-seattle-energy)** | Préparation des données et entraînement de modèles supervisés pour prédire la consommation énergétique des bâtiments de Seattle[cite: 76]. | `Python`, `Scikit-learn`, `Pandas`, `API REST`, `Git/GitHub`[cite: 76] | Feature engineering, entraînement/évaluation de modèles ML et exposition des résultats via API[cite: 76]. |
| **[P07 — Nos Cités Airbnb](https://github.com/GodiForge/p07-nos-cites-airbnb-mongodb)** | Conception, alimentation et analyse par pipelines d'agrégation d'une base NoSQL sur de grands volumes de données Airbnb[cite: 78]. | `Python`, `MongoDB`, `Aggregation Framework`, `NoSQL`[cite: 78] | Modélisation orientée documents, requêtage sur données massives et architecture de stockage NoSQL[cite: 78]. |
| **[P08 — Green & Coop](https://github.com/GodiForge/p08_green-and-coop)** | Déploiement, paramétrage et validation par tests d'une infrastructure complète de collecte, gouvernance et stockage de données[cite: 79]. | `Python`, `Airbyte`, `Docker`, `MongoDB`, `Tests`, `Gouvernance`[cite: 79, 80] | Construction d'un système complexe de gestion de données de bout en bout et exécution de plans de tests[cite: 79]. |
| **[P09 — InduTech Tickets POC](https://github.com/GodiForge/p09-indutech-tickets-poc)** | Modélisation d'une infrastructure Cloud et traitement de flux temps réel / distribués pour le suivi de tickets techniques[cite: 81, 82]. | `Cloud`, `Apache Spark`, `Redpanda`, `Databricks`, `Python`[cite: 81, 82] | Architecture Cloud scalable, traitement distribué (Spark), streaming temps réel et intégration au SI[cite: 81, 82]. |
| **[P10 — Bottleneck Pipeline](https://github.com/GodiForge/p10-bottleneck-kestra-pipeline)** | Création et ordonnancement automatisé d'un pipeline de flux de données avec transformations analytiques et tests de validation[cite: 83]. | `Kestra`, `DuckDB`, `Python`, `SQL`, `Tests automatisés`[cite: 83] | Orchestration de workflows (DAGs), manipulation rapide avec DuckDB et validation avant mise en prod[cite: 83]. |
| **[P11 — Puls-Events POC RAG](https://github.com/GodiForge/p11-puls-events-rag)** | Développement d'un assistant culturel RAG sur Open Agenda (`1 496` événements, `2 020` chunks) avec évaluation Ragas et interface Streamlit[cite: 84]. | `Python 3.12`, `LangChain`, `Mistral AI`, `Faiss`, `Ragas`, `pytest`, `Streamlit`[cite: 84] | Conception d'un pipeline RAG complet, embeddings, lutte contre les hallucinations et évaluation LLM[cite: 84]. |
| **[P12 — Sport Data Solution](https://github.com/GodiForge/p12-sport-data-solution-poc)** | Pilotage et automatisation de l'infrastructure data d'une plateforme sportive : ajustement des requêtes et suivi continu des flux[cite: 85]. | `Kestra`, `Databricks`, `SQL`, `Python`, `Data Monitoring`[cite: 85, 86] | Gestion d'un projet d'infrastructure, optimisation des pipelines et contrôle continu de l'intégration[cite: 85]. |
| **[P13 — Puls-Events MVP & Portfolio](https://github.com/GodiForge/p13_systeme_ia_du_poc_au_mvp_et_portfolio_data_engineer)** | Étude de design et pilotage du passage du POC au MVP scalable : architecture GCP/Qdrant, mémoire Redis, `smolagents`, RGPD et FinOps[cite: 87, 98]. | `GCP Cloud Run`, `Qdrant`, `Mistral AI`, `smolagents`, `Redis`, `FastAPI`, `Langfuse`[cite: 98] | Architecture IA scalable, cadrage produit (`MoSCoW`, risques, planning), chiffrage `Build/OPEX` et posture conseil[cite: 87, 98]. |

---

### Retour d'expérience : Ce qui me passionne & Les défis relevés

* **Ce que j'aime particulièrement :**
  * **Concevoir des architectures de données propres et pérennes :** modéliser des bases relationnelles (`SQL`) ou orientées documents (`MongoDB`) et structurer des flux `ETL` automatisés et fiables[cite: 57, 72, 78].
  * **Garantir la qualité et la gouvernance de la donnée :** auditer les sources, éliminer les anomalies en amont (héritage de mon poste de *Data Qualiticien*) et rendre les données directement exploitables par les métiers[cite: 55, 57, 73].
  * **Relier le code Python aux enjeux concrets :** passer d'un script isolé à un service industrialisé, documenté et testé[cite: 57].
* **Ce qui m'a le plus challengé (et fait progresser) :**
  * **Le basculement de l'infrastructure physique vers le Cloud 100 % managé :** venant d'un environnement technique orienté serveurs physiques, réseaux locaux et virtualisation *on-premise*, l'adoption des architectures serverless (`Cloud Run`), des pipelines distribués (`Spark`, `Databricks`) et du pilotage financier **FinOps** a représenté un changement de paradigme stimulant, désormais pleinement intégré[cite: 57, 81, 82].
  * **La rigueur de l'ingénierie logicielle collaborative :** l'intégration systématique des tests unitaires (`pytest`), des évaluations automatisées (`Ragas`) et des workflows `Git` a transformé ma manière de livrer du code en production[cite: 57, 76, 77].

---

### Me contacter

Vous recherchez un **Data Engineer** rigoureux, doté d'une solide culture de la qualité des données, des infrastructures et de l'industrialisation IA ? Échangeons ensemble :

* **LinkedIn :** [linkedin.com/in/mikael-godinho](https://www.linkedin.com/in/mikael-godinho/)
* **Email :** [mikael.godinho@gmail.com](mailto:mikael.godinho@gmail.com)
* **Localisation :** Tours / Région Centre-Val de Loire (Mobile & Télétravail)[cite: 55]
