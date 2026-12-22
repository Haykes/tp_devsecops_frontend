# Du code React aux fichiers servis par Nginx

Ce TP utilise une application React comme support pour construire une image Docker en deux étapes.

## Ce que j’ai appris

J’ai appris à séparer la compilation avec Node.js de la diffusion des fichiers statiques. Seul le contenu du dossier de production est copié dans l’image Nginx.

## Lire le Dockerfile

La première étape du [Dockerfile](Dockerfile) installe les dépendances et exécute `npm run build`. La seconde reprend le dossier `build/` et le place dans le répertoire web de Nginx.

## Essai local

Lancer `docker compose up --build`, puis ouvrir [localhost:3000](http://localhost:3000). Pour travailler directement sur React, utiliser `npm install` puis `npm start`.

Le [volet serveur du TP](https://github.com/Haykes/tp_devsecops_backend) porte sur le démarrage d’Express et de MySQL.

## Déploiement du TP

Le déploiement se déclenche manuellement depuis GitHub Actions sur `main`. Il nécessite un serveur de test et sa clé d’hôte vérifiée dans `SSH_KNOWN_HOSTS`.
