# jenkins testing webhooks 2
# TP 32 – Pipeline CI/CD avec Jenkins et SonarQube

## 1. Configuration de Jenkins

Installation de Jenkins et exécution d'un premier pipeline avec succès.

<img width="949" height="905" alt="1" src="https://github.com/user-attachments/assets/ad1e8f69-e79a-40f0-a9cb-1a7b44d98cc8" />


Vérification des étapes Build, Test et Deploy.

<img width="958" height="508" alt="2" src="https://github.com/user-attachments/assets/3e2aab24-544a-41b0-839b-77de2aca658f" />


## 2. Installation de SonarQube

Installation et démarrage de SonarQube avec Docker sur le port 9000.

Image 3

Création des deux projets `car` et `client`.

Image 4

## 3. Intégration de SonarQube avec Jenkins

Ajout des identifiants `sonar-car` et `sonar-client` dans Jenkins.

Image 5

Configuration des serveurs `SonarQube-Car` et `SonarQube-Client`.

Image 6

## 4. Configuration des outils

Configuration de Maven 3.9.11 et du JDK 17 dans Jenkins.

Image 7

## 5. Exécution du pipeline

Exécution réussie du build et analyse du code des microservices.

Image 8

Validation du Quality Gate des projets `car` et `client`.

Image 9

## 6. Configuration de Ngrok

Installation et lancement de Ngrok pour exposer Jenkins via une URL publique.

Image 10

## 7. Configuration du Webhook GitHub

Création d'un fork du dépôt GitHub et configuration du webhook.
Vérification réussie de la communication entre GitHub et Jenkins.

Image 11
