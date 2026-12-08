# UniRide - application web

Frontend de UniRide, une application de covoiturage destinée aux étudiants. L'interface permet aux conducteurs de proposer des trajets et aux utilisateurs de rechercher, réserver et suivre leurs déplacements.

Le projet a été réalisé en équipe. Ce dépôt contient l'application Angular ; l'API et le déploiement sont documentés dans des dépôts séparés.

## Fonctionnalités de l'interface

La documentation utilisateur du projet décrit les principaux parcours suivants :

- inscription et connexion avec identifiant ou adresse e-mail ;
- consultation et modification du profil ;
- ajout d'une photo de profil et gestion des documents justificatifs ;
- ajout et modification des informations du véhicule pour les conducteurs ;
- création de trajets ponctuels et récurrents ;
- recherche de trajets à partir d'une adresse de départ, d'une destination et d'une heure ;
- réservation et annulation d'une réservation ;
- consultation des trajets côté conducteur et côté passager ;
- notation du conducteur après un trajet.

Les statuts conducteur et passager dépendent de la validation des documents par un administrateur, comme décrit dans la documentation du projet.

## Technologies

- Angular 16
- TypeScript
- PrimeNG et PrimeFlex
- Angular Google Maps
- Chart.js
- QR code, affichage de PDF et notifications
- Docker pour l'exécution du frontend dans l'environnement de déploiement

## Organisation du dépôt

Le code Angular se trouve dans le dossier `UniRide/` :

```text
UniRide/
├── src/
│   ├── app/
│   ├── assets/
│   └── environements/
├── Dockerfile
├── angular.json
├── package.json
└── package-lock.json
```

## Prérequis

- Node.js et npm
- L'API [UniRide-SME](https://github.com/nayren23/UniRide-SME) démarrée et configurée

Certaines fonctionnalités dépendent de services externes, notamment Google Maps. Leur utilisation nécessite une configuration correspondante côté backend et frontend.

## Installation et lancement en local

Depuis la racine du dépôt :

```bash
cd UniRide
npm ci
npm start
```

Angular démarre le serveur de développement et indique l'adresse à ouvrir dans le terminal. Le script `npm start` démarre le serveur dans sa configuration de développement. Pour tester le parcours d'authentification avec les cookies sécurisés configurés côté backend, utiliser plutôt HTTPS.

Si vous avez besoin du serveur HTTPS utilisé par la configuration Docker, le dépôt prévoit des certificats dans `certs/`. Depuis le dossier `UniRide/`, la commande utilisée par le Dockerfile est :

```bash
npx ng serve --ssl true \
  --ssl-cert certs/flask-selfsigned.crt \
  --ssl-key certs/flask-selfsigned.key \
  --host 0.0.0.0
```

Les certificats doivent être fournis localement ; ne versionnez pas de clé privée.

## Build et tests

Depuis le dossier `UniRide/` :

```bash
npm run build
npm test
```

## Dépôts associés

- [UniRide-SME](https://github.com/nayren23/UniRide-SME) - API Flask
- [UniRide-DEPLOYMENT](https://github.com/nayren23/UniRide-DEPLOYMENT) - lancement des services avec Docker Compose

## Équipe

Projet réalisé avec Yassine Hamidi, Ayoub Bouaziz, Steven Yang et Grégoire Faure.

## État du projet

Projet universitaire réalisé en équipe. Le dépôt est conservé pour présenter le travail réalisé ; toute mise en ligne publique doit être précédée d'une revue de sécurité et de confidentialité, notamment à cause des documents justificatifs gérés par l'application.
