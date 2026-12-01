# 🐍 Formation Complète : Récupérer et Exploiter des Données via API en Python

Une formation pratique et progressive conçue pour maîtriser l'extraction, la sécurisation, la validation et l'exploitation de données issues d'API Web en Python.

---

## 🎯 Informations Générales

* **Public cible :** Data Analysts, Data Scientists, Développeurs Python, Débutants avancés
* **Prérequis :** Bases de Python (variables, listes, dictionnaires, boucles, fonctions)
* **Objectif pédagogique :** À l'issue de cette formation, vous serez capable de comprendre le fonctionnement d'une API web, d'interroger n'importe quelle API REST en Python (en requêtes de lecture et d'envoi), de sécuriser vos clés d'accès, de gérer la pagination et les aléas réseau, et de transformer des réponses JSON imbriquées en jeux de données exploitables et géolocalisés.

---

## 🗺️ Programme Détaillé de la Formation

### 1. Les Fondamentaux Théoriques du Web et des API
* Fonctionnement de l'architecture Client / Serveur et des API REST (analogie du restaurant et documentation Swagger/OpenAPI).
* Anatomie complète d'une requête HTTP/HTTPS : URL, endpoints, verbes HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), paramètres d'URL, en-têtes et corps de requête.
* Lecture et interprétation des codes de statut HTTP (familles 2xx, 3xx, 4xx dont le *Rate Limiting*, et 5xx).
* Correspondance entre le format universel JSON et les structures de données natives de Python.

### 2. Premiers pas avec la librairie `requests`
* Mise en place de l'environnement Python et des dépendances.
* Exécution d'une première requête `GET` sur l'API Adresse et la **Géoplateforme IGN**.
* Exploration et navigation dans une structure de réponse GeoJSON.
* **Exercice pratique :** Extraction de données météorologiques en temps réel via l'API Open-Meteo.

### 3. Paramètres de requête et En-têtes HTTP
* Bonnes pratiques de construction d'URL et gestion automatique de l'encodage des caractères spéciaux via dictionnaires de paramètres.
* Personnalisation des en-têtes HTTP (identification polie via `User-Agent` et négociation de format).
* **Exercice pratique :** Interrogation dynamique de l'API officielle du découpage administratif français.

### 4. Les Requêtes `POST` : Envoyer des Données ou un Fichier en Masse
* Différence entre l'envoi d'un payload JSON structuré et l'envoi de fichiers par lots (*batch*).
* Cas concret : géocodage massif d'un tableau de données CSV en mémoire vive via la Géoplateforme IGN sans création de fichier temporaire sur le disque.
* **Exercice pratique :** Simulation de création de ressources via requête `POST` sur JSONPlaceholder.

### 5. Authentification et Sécurité des Secrets
* Tour d'horizon des 4 mécanismes d'authentification courants : clé API en paramètre, clé API en en-tête, jeton *Bearer* et authentification basique.
* Protection stricte des secrets : séparation de la configuration via fichier `.env`, exclusion Git (`.gitignore`) et chargement sécurisé.
* Saisie interactive masquée pour les notebooks partagés et création de classes d'authentification personnalisées pour les API métiers (ex. API Sirene de l'INSEE).


### 6. Robustesse : Erreurs, Timeouts, Sessions et Retries
* Les 4 réflexes indispensables en production : prévention des blocages réseau via délais d'expiration, levée explicite des erreurs HTTP, réutilisation des connexions TCP avec les sessions et stratégie de réessais automatiques avec attente exponentielle (*Exponential Backoff*).
* **Exercice pratique :** Développement d'un client résilient capable de diagnostiquer plusieurs endpoints.

### 7. La Pagination : Récupérer l'Intégralité d'un Jeu de Données
* Maîtrise des 3 stratégies de pagination des API : par numéro de page, par décalage (*Offset/Limit*) et par curseur (*Next URL*).
* **Exercice pratique 6 :** Extraction complète d'un jeu de données multi-pages avec gestion de condition d'arrêt et temporisation de courtoisie.

### 8. Validation de Schéma & Performance Asynchrone
* Définition de contrats de données stricts et vérification automatique des types reçus pour prévenir les changements silencieux d'API.
* Passage à l'exécution asynchrone parallèle pour multiplier la vitesse de collecte lors d'appels multiples simultanés.

### 9. Exploitation Data, & Ouverture aux API d'IA
* Aplatissement automatique de structures JSON profondément imbriquées vers des tableaux analytiques prêts pour l'export (CSV, Excel, SQL).
* Conversion de coordonnées GPS en objets géométriques, calcul de centroïdes et génération de cartes interactives.
* Ouverture vers les API d'inférence de modèles d'Intelligence Artificielle (Hugging Face, OpenAI, Mistral, Anthropic, Openrouter ...) et exposition de modèles via FastAPI.
* **Exercice pratique :** Normalisation et structuration d'une réponse GeoJSON complexe.

---

## 🎓 Cas Pratique Final (Mini-Projet)

**Comparateur Météo & Géographique des Métropoles Françaises :**  
Conception d'un pipeline complet d'extraction multi-API croisant les données de géocodage et les prévisions météorologiques de 6 grandes villes françaises (Paris, Lyon, Marseille, Bordeaux, Lille, Strasbourg). Le projet intègre la gestion de session, le traitement des erreurs réseau, le calcul d'indicateurs métier (amplitude thermique) et l'export d'un rapport analytique final.

---

## 🛠️ Écosystème Technique Abordé

* **Requêtes & Asynchrone :** `requests`, `httpx`, `asyncio`
* **Robustesse & Validation :** `tenacity`, `pydantic`
* **Sécurité & Système :** `python-dotenv`, `getpass`, `io`, `os`
* **Data Science & Géospatial :** `pandas`, `geopandas`, `folium`
* **Sources de données & API explorées :** Géoplateforme IGN, API Adresse (`data.gouv.fr`), API Découpage Administratif, Open-Meteo, JSONPlaceholder, httpbin

---

## License

[GPL-3.0](https://choosealicense.com/licenses/gpl-3.0/)

## Contact

📫 How to reach me: *issam.eddine.kebiri@gmail.com*

🌐 My Portfolio: *<https://issam-kebiri.github.io/>*

🔗 Project Link: [https://github.com/issam-kebiri/Formation_Python_API](https://github.com/issam-kebiri/Formation_Python_API)
