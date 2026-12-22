# jenkins testing webhooks 2
# TP 32 – Pipeline CI/CD avec Jenkins et SonarQube

## 1. Configuration de Jenkins

Installation de Jenkins et exécution d'un premier pipeline avec succès.

<img width="949" height="905" alt="1" src="https://github.com/user-attachments/assets/ad1e8f69-e79a-40f0-a9cb-1a7b44d98cc8" />


Vérification des étapes Build, Test et Deploy.

<img width="958" height="508" alt="2" src="https://github.com/user-attachments/assets/3e2aab24-544a-41b0-839b-77de2aca658f" />


## 2. Installation de SonarQube

Installation et démarrage de SonarQube avec Docker sur le port 9000.

<img width="1918" height="936" alt="3" src="https://github.com/user-attachments/assets/5ba27356-6a41-490b-bd27-1c7adbc15c33" />


Création des deux projets `car` et `client`.

<img width="1919" height="987" alt="4" src="https://github.com/user-attachments/assets/d1eb7d28-ce24-4e6a-b00a-315489f76565" />


## 3. Intégration de SonarQube avec Jenkins

Ajout des identifiants `sonar-car` et `sonar-client` dans Jenkins.

<img width="954" height="551" alt="5" src="https://github.com/user-attachments/assets/46f66759-8c70-45c9-9dec-0cfaba674415" />


Configuration des serveurs `SonarQube-Car` et `SonarQube-Client`.

<img width="947" height="956" alt="6" src="https://github.com/user-attachments/assets/534d1611-d817-4700-bb19-fd2a2b91157e" />


## 4. Configuration des outils

Configuration de Maven 3.9.11 et du JDK 17 dans Jenkins.

<img width="962" height="566" alt="7" src="https://github.com/user-attachments/assets/91b45bec-974b-4721-85d9-07ceb747b06e" />

## 5. Exécution du pipeline

Exécution réussie du build et analyse du code des microservices.

<img width="960" height="840" alt="8" src="https://github.com/user-attachments/assets/189dfbca-0488-4f5d-8eaf-c6575904b563" />


Validation du Quality Gate des projets `car` et `client`.
<img width="664" height="551" alt="9" src="https://github.com/user-attachments/assets/14849e1a-c0e0-41ec-8875-a78e032d667c" />


## 6. Configuration de Ngrok

Installation et lancement de Ngrok pour exposer Jenkins via une URL publique.

<img width="952" height="479" alt="10" src="https://github.com/user-attachments/assets/53ea66a8-34bd-4556-b3d4-fccee19fe58c" />


## 7. Configuration du Webhook GitHub

Création d'un fork du dépôt GitHub et configuration du webhook.
Vérification réussie de la communication entre GitHub et Jenkins.
<img width="963" height="813" alt="11" src="https://github.com/user-attachments/assets/7a925813-ee47-424f-b9eb-a9f924f8e6d0" />

