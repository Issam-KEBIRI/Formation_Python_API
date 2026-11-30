# 🐍 Formation Complète : Récupérer et Exploiter des Données via API en Python

Une formation pratique et progressive conçue pour maîtriser l'extraction, la sécurisation, la validation et l'exploitation de données issues d'API Web en Python[cite: 1].

---

## 🎯 Informations Générales

* **Public cible :** Data Analysts, Data Scientists, Développeurs Python, Débutants avancés[cite: 1]
* **Prérequis :** Bases de Python (variables, listes, dictionnaires, boucles, fonctions)[cite: 1]
* **Objectif pédagogique :** À l'issue de cette formation, vous serez capable de comprendre le fonctionnement d'une API web, d'interroger n'importe quelle API REST en Python (en requêtes de lecture et d'envoi), de sécuriser vos clés d'accès, de gérer la pagination et les aléas réseau, et de transformer des réponses JSON imbriquées en jeux de données exploitables et géolocalisés[cite: 1].

---

## 🗺️ Programme Détaillé de la Formation

### 1. Les Fondamentaux Théoriques du Web et des API
* Fonctionnement de l'architecture Client / Serveur et des API REST (analogie du restaurant et documentation Swagger/OpenAPI)[cite: 1].
* Anatomie complète d'une requête HTTP/HTTPS : URL, endpoints, verbes HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), paramètres d'URL, en-têtes et corps de requête[cite: 1].
* Lecture et interprétation des codes de statut HTTP (familles 2xx, 3xx, 4xx dont le *Rate Limiting*, et 5xx)[cite: 1].
* Correspondance entre le format universel JSON et les structures de données natives de Python[cite: 1].

### 2. Premiers pas avec la librairie `requests`
* Mise en place de l'environnement Python et des dépendances[cite: 1].
* Exécution d'une première requête `GET` sur l'API Adresse et la **Géoplateforme IGN**[cite: 1].
* Exploration et navigation dans une structure de réponse GeoJSON[cite: 1].
* **Exercice pratique 1 :** Extraction de données météorologiques en temps réel via l'API Open-Meteo[cite: 1].

### 3. Paramètres de requête et En-têtes HTTP
* Bonnes pratiques de construction d'URL et gestion automatique de l'encodage des caractères spéciaux via dictionnaires de paramètres[cite: 1].
* Personnalisation des en-têtes HTTP (identification polie via `User-Agent` et négociation de format)[cite: 1].
* **Exercice pratique 2 :** Interrogation dynamique de l'API officielle du découpage administratif français[cite: 1].

### 4. Les Requêtes `POST` : Envoyer des Données ou un Fichier en Masse
* Différence entre l'envoi d'un payload JSON structuré et l'envoi de fichiers par lots (*batch*)[cite: 1].
* Cas concret : géocodage massif d'un tableau de données CSV en mémoire vive via la Géoplateforme IGN sans création de fichier temporaire sur le disque[cite: 1].
* **Exercice pratique 3 :** Simulation de création de ressources via requête `POST` sur JSONPlaceholder[cite: 1].

### 5. Authentification et Sécurité des Secrets
* Tour d'horizon des 4 mécanismes d'authentification courants : clé API en paramètre, clé API en en-tête, jeton *Bearer* et authentification basique[cite: 1].
* Protection stricte des secrets : séparation de la configuration via fichier `.env`, exclusion Git (`.gitignore`) et chargement sécurisé[cite: 1].
* Saisie interactive masquée pour les notebooks partagés et création de classes d'authentification personnalisées pour les API métiers (ex. API Sirene de l'INSEE)[cite: 1].
* **Exercice pratique 4 :** Conception d'une classe d'authentification réutilisable avec en-tête propriétaire[cite: 1].

### 6. Robustesse : Erreurs, Timeouts, Sessions et Retries
* Les 4 réflexes indispensables en production : prévention des blocages réseau via délais d'expiration, levée explicite des erreurs HTTP, réutilisation des connexions TCP avec les sessions et stratégie de réessais automatiques avec attente exponentielle (*Exponential Backoff*)[cite: 1].
* **Exercice pratique 5 :** Développement d'un client résilient capable de diagnostiquer plusieurs endpoints[cite: 1].

### 7. La Pagination : Récupérer l'Intégralité d'un Jeu de Données
* Maîtrise des 3 stratégies de pagination des API : par numéro de page, par décalage (*Offset/Limit*) et par curseur (*Next URL*)[cite: 1].
* **Exercice pratique 6 :** Extraction complète d'un jeu de données multi-pages avec gestion de condition d'arrêt et temporisation de courtoisie[cite: 1].

### 8. Validation de Schéma & Performance Asynchrone
* Définition de contrats de données stricts et vérification automatique des types reçus pour prévenir les changements silencieux d'API[cite: 1].
* Passage à l'exécution asynchrone parallèle pour multiplier la vitesse de collecte lors d'appels multiples simultanés[cite: 1].
* **Exercice pratique 7 :** Collecte parallèle asynchrone couplée à une validation stricte des schémas[cite: 1].

### 9. Exploitation Data, Dimension Géospatiale & Ouverture aux API d'IA
* Aplatissement automatique de structures JSON profondément imbriquées vers des tableaux analytiques prêts pour l'export (CSV, Excel, SQL)[cite: 1].
* Conversion de coordonnées GPS en objets géométriques, calcul de centroïdes et génération de cartes interactives[cite: 1].
* Ouverture vers les API d'inférence de modèles d'Intelligence Artificielle (Hugging Face, OpenAI, Mistral, Anthropic) et exposition de modèles via FastAPI[cite: 1].
* **Exercice pratique 8 :** Normalisation et structuration d'une réponse GeoJSON complexe[cite: 1].

---

## 🎓 Cas Pratique Final (Mini-Projet)

**Comparateur Météo & Géographique des Métropoles Françaises :**  
Conception d'un pipeline complet d'extraction multi-API croisant les données de géocodage et les prévisions météorologiques de 6 grandes villes françaises (Paris, Lyon, Marseille, Bordeaux, Lille, Strasbourg)[cite: 1]. Le projet intègre la gestion de session, le traitement des erreurs réseau, le calcul d'indicateurs métier (amplitude thermique) et l'export d'un rapport analytique final[cite: 1].

---

## 🛠️ Écosystème Technique Abordé

* **Requêtes & Asynchrone :** `requests`, `httpx`, `asyncio`[cite: 1]
* **Robustesse & Validation :** `tenacity`, `pydantic`[cite: 1]
* **Sécurité & Système :** `python-dotenv`, `getpass`, `io`, `os`[cite: 1]
* **Data Science & Géospatial :** `pandas`, `geopandas`, `folium`[cite: 1]
* **Sources de données & API explorées :** Géoplateforme IGN, API Adresse (`data.gouv.fr`), API Découpage Administratif, Open-Meteo, JSONPlaceholder, httpbin[cite: 1]

---

## License

[GPL-3.0](https://choosealicense.com/licenses/gpl-3.0/)

## Contact

📫 How to reach me: *issam.eddine.kebiri@gmail.com*

🌐 My Portfolio: *<https://issam-kebiri.github.io/>*

🔗 Project Link: [https://github.com/issam-kebiri/UniversityProjects](https://github.com/issam-kebiri/Formation_Python_API)