# My Coach — version web iPhone

## Tester
Ouvre `index.html` dans un navigateur pour un aperçu local. Pour l'installer comme application web (PWA), héberge le dossier sur un site HTTPS, puis ouvre son adresse dans Safari sur iPhone > bouton Partager > Sur l'écran d'accueil.

## Fonctionnalités présentes
- Tableau de bord et macros quotidiennes
- Création de séances et sélection d'exercices
- Charges, séries, répétitions et chronomètre de récupération
- Journal alimentaire avec saisie des macros
- Agenda mensuel
- Profil et estimation calorique
- Coach de démonstration basé sur les données locales
- Stockage local dans le navigateur
- Manifest et service worker pour installation PWA / cache de base

## À savoir
Le coach IA connecté et la recherche Internet en temps réel ne sont pas encore branchés. Pour les activer de façon sûre, il faudra un petit backend HTTPS avec une clé API conservée côté serveur (jamais dans le JavaScript public). Les données restent locales à ce stade. Pas de base alimentaire, scan code-barres, Apple Santé ni synchronisation iCloud pour l'instant.

Les calculs nutritionnels sont des estimations générales, non des prescriptions médicales. Le code est un prototype à tester avant une utilisation régulière.
