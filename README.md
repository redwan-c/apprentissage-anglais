# 🇬🇧 Apprentissage de l’anglais – Plateforme ludique (Flask)

## Description
Plateforme web permettant d’apprendre l’anglais de manière ludique à travers un **jeu de type escape game** intégrant plusieurs mini-jeux.  
Ces mini-jeux visent à travailler la **construction de phrases et de textes en anglais**, ainsi que la **ponctuation**.

Le site est accompagné d’une version mobile et s’appuie sur une base de données pour relier les différents modules pédagogiques.

Projet universitaire – Projet tutoré de 2ᵉ année.

---

## Objectifs pédagogiques
- Proposer une plateforme ludique pour l’apprentissage de l’anglais
- Mettre en pratique le développement web full-stack
- Concevoir un système interactif combinant site web et jeu
- Utiliser une base de données pour gérer les contenus pédagogiques

---

## Fonctionnalités
- Site web éducatif en anglais
- Jeu de type escape game avec mini-jeux
- Exercices sur la construction de phrases et textes
- Gestion des utilisateurs (élèves / administrateur)
- Base de données pour les contenus et utilisateurs
- Version mobile du site

---

## Technologies utilisées
- Python
- Flask
- SQLite
- HTML / CSS / JavaScript
- Node.js (serveur du jeu)

---

## Lancer le projet en local

### Prérequis
- Python 3
- SQLite
- Node.js
- virtualenv

### Installation
```bash
git clone https://gitlab.com/moqim.ghizlan/apprentissage-anglais-g2.git
cd apprentissage-anglais-g2
virtualenv env
source env/bin/activate
pip install -r requirements.txt
```

### Initialisation de la base de données et Lancer le serveur Flask
```bash
python run.py drop
python run.py create
python run.py init
python run.py run
```

### Lancer le jeu
```bash
node node app/static/Build_Game/serveur.js
```

## Limites du projet
- Pas de fonctionnalité de communication entre professeur et élève
- Pas d’ajout de nouveaux tilesets pour la personnalisation de la carte
- Pas d’intégration de mini-jeux dans l’éditeur de cartes

## Équipe

- Redwan Omari (chef de projet)
- Moqim Ghizlan (vice chef de projet)
- Axel Tarrou
- Pierre Girault
- Bilal Essalak
- Valentin Labbe
