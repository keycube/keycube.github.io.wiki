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

# Rapport de Session - Finalisation Modélisation & Logique 3D
## Date : 22 février 2026
## Période concernée : Fin de la Phase 3 (Modélisation avancée)

## 1. Objectif de la session
Suite à la mise en place de l'architecture Jekyll la semaine dernière, l'objectif de cette session était de finaliser le modèle 3D du clavier cubique pour qu'il ne soit plus seulement un objet visuel, mais une structure logique prête à recevoir les données expérimentales (Phase 4). Il s'agissait également d'améliorer l'esthétique et l'ergonomie visuelle du prototype.

## 2. Travaux réalisés
### A. Implémentation de la logique d'identification (Mapping)
Pour permettre la visualisation future des heatmaps, il était impératif que chaque touche du cube soit identifiable de manière unique par le programme.

Système d'ID unique : J'ai modifié l'algorithme de génération du clavier pour attribuer un identifiant unique à chaque touche (ex: R1 pour Right-1, G12 pour Green-12) stocké dans les métadonnées de l'objet 3D ([userData]).
Correspondance Données/Visuel : J'ai aligné la nomenclature des faces du cube avec celle du fichier de données [preferences.csv] :
Top = Y (Yellow)
Bottom = W (White)
Right = R (Red)
Left = B (Blue)
Front = G (Green)

### B. Amélioration du Design et de l'Expérience Utilisateur (UX)
Plusieurs ajustements ont été faits pour rendre le modèle plus agréable et réaliste :

Code couleur sémantique : Les touches sont désormais colorées selon la face à laquelle elles appartiennent (Jaune, Blanc, Rouge, Bleu, Vert), offrant un repère visuel immédiat à l'utilisateur.
Interaction "Hover" intelligente : J'ai corrigé le comportement du survol de la souris. Désormais, lorsqu'on quitte une touche, elle retrouve sa couleur d'origine (et non une couleur par défaut incorrecte).
Esthétique du Cube :
La couleur du corps du cube a été ajustée à un beige "Tan" (#D2B48C) pour un aspect plus naturel et moins agressif que le blanc pur.
Geometry Upgrade : J'ai remplacé la géométrie cubique standard par une [RoundedBoxGeometry]. Les arêtes du cube sont maintenant légèrement arrondies, offrant un rendu plus moderne et "fini".

### C. Refactoring Technique
Nettoyage du code : Suppression des matériaux par défaut inutilisés ("orange") pour une logique de code plus claire (baseMaterial = white).
Intégration de nouveaux modules Three.js ([RoundedBoxGeometry]) via l'import map.

## 3. Conclusion et Suite
La Phase 3 (Modélisation 3D) est officiellement terminée. Le prototype est visuellement abouti et, surtout, "intelligent" : chaque touche sait qui elle est.

### Prochaines étapes (Phase 4 - Intégration) :

Charger le fichier CSV ([preferences.csv]) dans l'application via JavaScript.
Créer une fonction qui lira les valeurs du fichier (ex: la valeur de chaleur pour "R1") et modifiera dynamiquement la couleur ou l'intensité de la touche correspondante sur le modèle 3D.Rapport de Session - Finalisation Modélisation & Logique 3D