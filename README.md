# Bonjour, moi c'est Romain 👋

**IA engineer en alternance** · Mastère Expert IA (Ynov) · data & IA chez **Europa Organisation** (congrès médicaux et scientifiques), à Toulouse.

Avant la data, j'ai été technicien son et lumière au Club Med, DJ de mariages, puis responsable logistique dans l'événementiel. J'en garde le goût des choses qui doivent marcher le jour J, sans deuxième prise.
Reconversion en 2024 : bootcamp data analyst à la Wild Code School, puis le Mastère en alternance. Ce qui me plaît, c'est la technique : construire, mettre en production, comprendre pourquoi ça casse.

## Ce que je fais en ce moment

- **En entreprise** : tableaux de bord post-congrès et automatisation. Des jobs Talend génériques, pilotés par un simple fichier de config, et un outil Python qui clone des tableaux de bord DigDash ([Digdash_cloner](https://github.com/Romain-Data/Digdash_cloner)) : **~30 % de temps de développement gagné par congrès**. Aujourd'hui, migration vers une nouvelle stack (Airbyte, Dagster, Snowflake, Terraform) et premiers tableaux de bord en Streamlit in Snowflake.
- **À l'école** : je dirige le labo Hugging Face de la promo (3 modèles à fine-tuner et publier : détection d'images générées par IA, inventaire de briques Lego, dérive malveillante des LLM). Projet de fin d'études : prédire le remplissage des stations VélôToulouse à deux heures.

## Projets à regarder

| Projet | En bref | Stack |
| --- | --- | --- |
| 🗂️ [obsidian-vault-mcp](https://github.com/Romain-Data/obsidian-vault-mcp) | Serveur MCP distant qui donne à Claude un accès contrôlé à mes notes Obsidian auto-hébergées. OAuth 2.1 + TOTP écrit à la main, aucune suppression possible, conflits d'écriture gérés par ETag. En service tous les jours sur mon Raspberry Pi. | Python, MCP, OAuth 2.1, WebDAV, Docker, CI |
| 🚚 [Industrialisation_IA_dans_cloud](https://github.com/Romain-Data/Industrialisation_IA_dans_cloud) | D'un notebook à la production : API de prédiction (livraison express), file de traitement, registre de modèles, CI/CD, déploiement préprod/prod sur un VPS. | FastAPI, Docker, GitHub Actions, Coolify |
| 🔎 [RAG-ynov](https://github.com/Romain-Data/RAG-ynov) | RAG sur les documents de l'école : recherche hybride (vecteurs denses + BM25), embeddings en local. | LangGraph, Qdrant, FastEmbed, FastAPI |
| 🍏 [Yazio-bot](https://github.com/Romain-Data/Yazio-bot) | Je prends mon repas en photo sur Telegram, un LLM estime les calories et tout part dans Yazio. | n8n, Telegram, FastAPI, LLM |
| 🧬 [jpo_project](https://github.com/Romain-Data/jpo_project) | Stand de portes ouvertes : reconnaissance faciale en direct, passeport numérique créé depuis le smartphone. | OpenCV, Python, JS |
| 🧰 [CookieCutter_template](https://github.com/Romain-Data/CookieCutter_template) | Mon point de départ pour tout nouveau projet Python. | uv, Ruff, Pytest, Docker, CI |

Et à côté : j'auto-héberge mon propre cloud (Nextcloud, sauvegardes chiffrées hors site testées par une vraie restauration, surveillance externe). C'est là que j'apprends le plus sur ce qui se passe *après* le déploiement.

## Outils

![Python](https://img.shields.io/badge/Python-3670A0?logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?logo=fastapi)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?logo=qdrant&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-191919?logo=anthropic&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white)
![Dagster](https://img.shields.io/badge/Dagster-4F43DD)
![Airbyte](https://img.shields.io/badge/Airbyte-615EFF?logo=airbyte&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0db7ed?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)

## Hors écran

Tennis depuis six ans, et juge-arbitre de tennis (JAT2) : organiser un tournoi, c'est aussi de la logistique.

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/romain-collery-4178b1130/)

---

**In English** — I'm an AI engineer apprentice (Master's in AI, Ynov) working on data and AI at Europa Organisation, a medical-congress organiser in Toulouse. Career changer: sound engineer and event logistics before 2024. I like building things that run in production: a remote MCP server with hand-written OAuth 2.1 that gives Claude safe access to my notes, an ML model taken from notebook to CI/CD, a hybrid-search RAG. Feel free to reach out on LinkedIn.
