# Portfolio de Cheïck Abdoul Aziz BOUGOUM

**Élève ingénieur Données et IA**

Site portfolio d'une page, hébergé avec GitHub Pages : **[cheickbougoum90-web.github.io](https://cheickbougoum90-web.github.io/)**

Je suis élève ingénieur en dernière année à l'ESMT Dakar (spécialité Données et Intelligence Artificielle). Ce site présente mes projets, mes compétences et un formulaire de contact. Je recherche un **stage de fin d'études** en data engineering, data science ou IA.

## 🚀 Projets

### Data Science et IA

| Projet | Technologies | Dépôt |
| --- | --- | --- |
| Assistant d'élevage 100 % local : LLM et RAG (projet d'équipe) | Ollama, Qwen3.5, ChromaDB, Gradio | [veille-llm-elevage](https://github.com/cheickbougoum90-web/veille-llm-elevage) |
| Scoring du risque de crédit (en cours) | XGBoost, SHAP, FastAPI, Docker | [credit-risk-scoring](https://github.com/cheickbougoum90-web/credit-risk-scoring) |
| Agents IA et LLM locaux pour le microcrédit (stage Formuloo) | Agent Framework, LangGraph, Ollama, TRL | [microcredit-llm-agents-dpo](https://github.com/cheickbougoum90-web/microcredit-llm-agents-dpo) |
| Robustesse des détecteurs d'objets : CNN contre Transformer (binôme) | PyTorch, YOLOv8, RT-DETR | [domain-shift-detection](https://github.com/cheickbougoum90-web/domain-shift-detection) |

### Data Engineering et bases de données

| Projet | Technologies | Dépôt |
| --- | --- | --- |
| Traitement batch et streaming avec Spark sur YARN (TP guidé) | Spark, Hadoop YARN, Docker, Scala, Java | [spark-batch-streaming-yarn-docker](https://github.com/cheickbougoum90-web/spark-batch-streaming-yarn-docker) |
| API REST Airbnb NYC | Node.js, Express, Mongoose, MongoDB Atlas | [airbnb-api](https://github.com/cheickbougoum90-web/airbnb-api) |
| Haute disponibilité avec un ReplicaSet MongoDB (équipe de 3) | MongoDB, PowerShell | [mongodb-replicaset](https://github.com/cheickbougoum90-web/mongodb-replicaset) |

### Infrastructure, cloud et réseaux

| Projet | Technologies | Dépôt |
| --- | --- | --- |
| Laboratoire SDN conteneurisé | Mininet, Floodlight, FastAPI, Docker Compose | [sdn-mininet-floodlight-lab](https://github.com/cheickbougoum90-web/sdn-mininet-floodlight-lab) |
| Virtualisation VMware ESXi 6.5 sur Dell R720 (équipe de 11) | VMware ESXi, RAID 5, Dell PowerEdge | [esxi65-install-raid5-dell-r720](https://github.com/cheickbougoum90-web/esxi65-install-raid5-dell-r720) |

## 🛠️ Compétences

- **Data Engineering** : SQL (Oracle), MongoDB, Neo4j, Spark, Hadoop (HDFS, YARN), Hive, ETL et data warehouse, Docker, Linux, AWS.
- **Data Science et IA** : Python, scikit-learn, XGBoost, SHAP, PyTorch, YOLOv8, RT-DETR, OpenCV, LLM en local (Ollama), RAG, agents IA, fine tuning (LoRA, DPO).
- **Analyse et mise en service** : Power BI, Tableau, qualité des données, FastAPI, Gradio, Git, Bash, Java, C.

## 📁 Structure du dépôt

```
cheickbougoum90-web.github.io/
├── index.html                          Page unique du site
├── favicon-32x32.png                   Icône de l'onglet
└── assets/
    ├── css/style.css                   Styles
    ├── js/main.js                      Scripts de la page
    ├── CV_Cheick_BOUGOUM_Data_IA.pdf   CV téléchargeable
    └── images/
        ├── image_profil.JPEG           Photo de profil
        └── projects_images/            Aperçus des projets
```

## 💻 Tester le site en local

```bash
git clone https://github.com/cheickbougoum90-web/cheickbougoum90-web.github.io.git
cd cheickbougoum90-web.github.io
python -m http.server 8000
```

Ouvrir ensuite `http://localhost:8000`. Après un `git push` sur la branche `main`, GitHub Pages met le site à jour en quelques minutes.

## ✏️ Ajouter un projet

1. Déposer l'image d'aperçu dans `assets/images/projects_images/`. GitHub Pages distingue les majuscules : `.JPG` et `.jpg` sont deux noms différents.
2. Copier une carte `project-card` dans la bonne catégorie de `index.html`, puis renseigner le titre, la description et le lien du dépôt.
3. Pour afficher un schéma ou une capture en entier, garder la classe `fit-contain` sur l'image.

## 📬 Contact

[LinkedIn](https://www.linkedin.com/in/cheick-bougoum) · [GitHub](https://github.com/cheickbougoum90-web) · cheickbougoum90@gmail.com

## Crédits

Le site est construit à partir d'un modèle de portfolio pour GitHub Pages, adapté et complété avec mes projets, mes textes et mes visuels.
