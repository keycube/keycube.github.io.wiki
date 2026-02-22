# Rapport d'Avancement - Projet Heatmap 3D
## Date : 15 février 2026
## Période concernée : Semaine 4 (Phase 3 – Conception de l’architecture)

## 1. Contexte de la session
Conformément à l'échéancier du projet (Semaines 4-5 : Conception de l’architecture de l’application), cette session de travail s'est concentrée sur la mise en place de l'infrastructure logicielle web qui hébergera la visualisation 3D. L'objectif était de passer d'un prototype "fichier unique" à une architecture de site statique modulaire et professionnelle.

## 2. Taches réalisées
### A. Mise en place de l'architecture Jekyll : 
* J'ai initialisé et configuré une nouvelle instance Jekyll pour structurer le projet. Ce choix technologique répond à l'objectif de "Concevoir une architecture logicielle modulaire et réutilisable" mentionné dans le plan de projet.
* Mise en place de l'arborescence standard (_layouts, assets, _config.yml).
* Séparation de la logique de présentation (HTML/Layouts) et la logique 3D (JavaScript). Le code 3D a été migré vers [main.js]. Un template global [default.html] a été créé pour assurer la cohérence des pages.
* Ajout d'un [README.md] et d'un Gemfile pour faciliter l'installation des dépendances et le déploiement futur.

### B. Migration et Modernisation du code Three.js
* Lors de l'intégration du prototype existant ("Hello World") dans la nouvelle architecture, une refonte de la gestion des dépendances a été nécessaire pour s'aligner sur les standards actuels du développement web 3D.

* Problème rencontré : L'utilisation des balises <script> classiques pour charger [OrbitControls] provoquait des erreurs (ReferenceError) car les versions récentes de Three.js (r150+) ont déprécié ces méthodes au profit des modules ES.
* Solution technique (ES Modules) : Mise en place d'une Import Map dans le fichier HTML pour déclarer les chemins des bibliothèques.
Refactorisation du fichier [main.js] pour utiliser la syntaxe [import * as THREE] et [import { OrbitControls }], remplaçant les variables globales.

### 3. État d'avancement par rapport au plan
Nous sommes en phase avec l'échéancier prévu pour la Phase 3.

* Architecture logicielle : La structure Jekyll est en place et fonctionnelle.
* Validité technique : Le modèle cubique généré procéduralement s'affiche correctement dans ce nouvel environnement.
* Modélisation avancée : La prochaine étape consistera à affiner le modèle 3D du clavier (positionnement précis des touches selon les données).

### 4. Prochaines étapes (Semaine 5)
Finalisation de l'architecture pour supporter l'injection de données JSON (les heatmaps).

Début de la Phase 3 (suite) : Affinement de l'organisation spatiale du clavier cubique pour qu'il corresponde exactement aux spécifications expérimentales.``