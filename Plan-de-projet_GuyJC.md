# Proposition de projet – Clavier cubique 3D interactif basé sur des données expérimentales
## 1. Définition du sujet du projet

Le projet consiste à concevoir et développer une application web permettant la visualisation interactive en trois dimensions d’un clavier cubique, en intégrant des données expérimentales issues de recherches sur l’utilisation des doigts lors de la frappe.

Les données fournies par le superviseur décrivent les préférences d’association entre les doigts et les touches observées lors d’expérimentations menées auprès d’utilisateurs. Le projet vise à exploiter ces données afin de proposer une représentation visuelle et analytique de ces préférences à l’aide de la bibliothèque Three.js en JavaScript.

L’application devra être conçue de manière générique et réutilisable, de sorte qu’elle puisse être adaptée ultérieurement à d’autres jeux de données similaires sans modification majeure de l’architecture logicielle.

## 2. Contexte et environnement du projet

Le projet est réalisé dans le cadre d’un cours individualisé de type Projet, supervisé par un professeur du Département d’informatique et de mathématique (DIM), Damien Brun.

Les travaux s’inscrivent dans un contexte de recherche appliquée, où l’objectif est de faire le lien entre l'analyse de données expérimentales, la modélisation tridimensionnelle et la visualisation interactive orientée utilisateur.

### Environnement technique

**Langage : **JavaScript

**Librairie 3D :** Three.js

**Environnement de développement :** navigateur web moderne

**Gestion du code et de la documentation : **GitHub (dépôt du professeur, Wiki inclus)

## 3. Problématique

Les données issues d’expérimentations utilisateur sont souvent difficiles à interpréter lorsqu’elles sont présentées uniquement sous forme de tableaux ou de statistiques. Dans le cas spécifique d’un clavier cubique, la compréhension des préférences doigt-touche gagne à être appuyée par une représentation spatiale et visuelle permettant d’identifier rapidement les zones les plus sollicitées, de comparer les préférences entre différents doigts et d’explorer les données de façon interactive. Le défi du projet est donc de traduire des données abstraites en une visualisation 3D pertinente, tout en conservant une architecture suffisamment souple pour accueillir d’autres ensembles de données.

## 4. Objectifs du projet
### Objectif général

Développer une application web interactive permettant de visualiser un clavier cubique en trois dimensions, intégrant des données expérimentales sur les préférences d’utilisation des doigts, à l’aide de la bibliothèque Three.js.

### Objectifs spécifiques :

- Analyser et comprendre la structure des données expérimentales fournies

- Identifier les relations principales entre doigts et touches

- Concevoir un modèle 3D fidèle à la structure d’un clavier cubique

- Intégrer les données dans la visualisation (couleurs, intensité, mise en évidence)

- Offrir des interactions de base (rotation, zoom, sélection ou survol des touches)

- Concevoir une architecture logicielle modulaire et réutilisable

- Valider la cohérence visuelle des résultats avec les données expérimentales


## 5. Méthodologie et déroulement du projet

Le projet sera réalisé de manière itérative, avec des rencontres de suivi hebdomadaires chaque jeudi avec le superviseur.

**Phase 1 –** Démarrage et prise en main (début de session) - Lecture et compréhension des données fournies - Analyse des besoins fonctionnels - Revue des concepts essentiels de Three.js

**Phase 2 –** Analyse et préparation des données - Structuration des données pour l’intégration dans l’application - Identification des métriques pertinentes à visualiser - Définition des règles de correspondance données ↔ visualisation

**Phase 3 –** Modélisation 3D du clavier cubique - Création de la scène 3D - Modélisation des touches et du cube - Organisation spatiale cohérente du clavier

**Phase 4 –** Intégration des données et interactions - Liaison des données expérimentales au modèle 3D - Implémentation des mécanismes visuels (codes couleur, intensité, etc.) - Ajout des interactions utilisateur

**Phase 5 –** Validation et finalisation - Tests avec différents ensembles de données - Ajustements visuels et techniques - Nettoyage du code et documentation - Préparation du rapport final

## 6. Échéancier prévisionnel

| Période | Dates | Phase | Activités prévues | Livrables / Points de suivi |
|--------|-------|-------|------------------|-----------------------------|
| Semaine 1 | 26 janv. – 1 fév. 2026 | Phase1-Démarrage | Prise de connaissance du projet et des attentes du superviseur<br>Lecture et compréhension des données expérimentales<br>Installation et configuration de l’environnement Three.js et test « Hello World » | Plan de projet validé<br>Rencontre de suivi du jeudi |
| Semaines 2–3 | 2 fév. – 15 fév. 2026 | Phase2-Analyse | Analyse détaillée des données fournies<br>Identification des préférences doigt–touche<br>Définition des règles de visualisation | Synthèse d’analyse des données<br>Validation des choix de visualisation |
| Semaines 4–5 | 16 fév. – 1 mars 2026 | Phase3-Conception | Conception de l’architecture de l’application<br>Définition des modules (données, rendu 3D, interactions)<br>Maquettage du clavier cubique | Architecture logicielle validée |
| Semaines 6–7 | 2 mars – 15 mars 2026 | Phase3-Modélisation 3D | Création de la scène Three.js<br>Modélisation du clavier cubique et des touches<br>Organisation spatiale et tests visuels | Prototype 3D fonctionnel |
| Semaines 8–9 | 16 mars – 29 mars 2026 | Phase4-Intégration des données | Liaison des données expérimentales au modèle 3D<br>Implémentation des codes couleur et indicateurs visuels | Visualisation dynamique des données |
| Semaines 10–11 | 30 mars – 12 avril 2026 | Phase4-Interactions | Ajout des interactions utilisateur (rotation, zoom, survol, sélection)<br>Optimisation de l’expérience utilisateur | Version interactive complète |
| Semaines 12–13 | 13 avril – 26 avril 2026 | Phase5-Validation | Tests avec différents jeux de données<br>Ajustements visuels et techniques<br>Amélioration de la réutilisabilité | Version stabilisée de l’application |
| Semaine 14 | 27 avril – 30 avril 2026 | Phase5-Finalisation | Nettoyage du code<br>Documentation du projet<br>Préparation du rapport final | Application finale prête |
| 30 avril 2026 | 30 avril 2026 | Clôture | Dépôt final du projet et du rapport | Projet terminé |


## 7. Résultats escomptés

À la fin du projet, les résultats attendus sont :

- Une application web fonctionnelle de visualisation 3D

- Un modèle de clavier cubique interactif intégrant des données réelles

- Une architecture réutilisable pour d’autres jeux de données

- Une documentation claire du projet et de la démarche

- Intégration de l'application dans le site web officiel du projet

- Un rapport final conforme aux exigences du DIM