# Warframe Worldstate — Releases

Dépôt public des installateurs Windows signés et des manifestes de mise à jour de Warframe Worldstate.

## Rôle du dépôt

Ce dépôt distribue les versions installables de l’application. Il ne contient pas son code source.

## Artefacts publiés

Chaque release peut contenir l’installateur Windows `.exe`, sa signature `.sig` et le manifeste Tauri `latest.json`. Les fichiers sont joints aux [releases](https://github.com/jdtaccounts-create/warframe-worldstate-releases/releases), pas au dossier de code source.

## Mises à jour

Warframe Worldstate récupère le manifeste et les installateurs depuis ce dépôt public. L’application n’a pas besoin d’une connexion GitHub pour vérifier ou télécharger une mise à jour.

## Dépôt source

Le code privé est conservé dans [jdtaccounts-create/warframe-worldstate](https://github.com/jdtaccounts-create/warframe-worldstate). GitHub Actions y construit les installateurs signés et les publie ici.

## Données

Ce dépôt ne contient pas de dossier de données de jeu distinct. L’application inclut son instantané local de secours dans ses ressources; les données en direct sont récupérées par l’application.