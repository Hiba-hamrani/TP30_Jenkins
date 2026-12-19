# TP 30 — Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

**Auteur :** Hibatalah Hamrani — 5IIR, EMSI Marrakech
**Cours :** Architecture Microservices — Pr. Lachgar

## Objectif

Automatiser la chaîne **GitHub → Jenkins → Maven → Docker** : à chaque `git push`, GitHub prévient Jenkins par un webhook (exposé sur Internet avec ngrok). Jenkins récupère le code, construit le projet Spring Boot, crée l'image Docker et relance le conteneur.

```
git push ──► GitHub ──webhook──► ngrok ──► Jenkins (localhost:8080)
                                              │
                    Git Clone → Build (mvn) → Docker Image → Run (port 8585)
```

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `POV-JAVA/` | Projet Spring Boot de base (https://github.com/lachgar/jenkins.git), application sur le port 8282 |
| `POV-JAVA/Dockerfile` | Image `eclipse-temurin:17-jre` qui lance le jar |
| `Jenkinsfile` | Pipeline pour Jenkins sous Windows (commandes `bat`) |
| `Jenkinsfile.linux` | Même pipeline pour Jenkins dans un conteneur (commandes `sh`) |

## Le pipeline

| Étape | Commande | Rôle |
|---|---|---|
| Git Clone | `checkout` de `https://github.com/Hiba-hamrani/TP30_Jenkins.git` (branche `main`) | Récupère le code |
| Build | `mvn clean install` dans `POV-JAVA` | Compile, lance les tests, produit le jar |
| Create Docker Image | `docker build -t lachgar/pos .` | Construit l'image |
| Run | `docker rm -f test-pos` puis `docker run --name test-pos -d -p 8585:8282 lachgar/pos` | Remplace l'ancien conteneur |

Ajouts par rapport à l'énoncé :
- suppression de l'ancien conteneur `test-pos` avant `docker run`, sinon le 2ᵉ build échoue (nom déjà utilisé) ;
- `buildDiscarder` : seuls les 10 derniers builds sont gardés ;
- `deleteDir()` après chaque build : le workspace est nettoyé.

## 1. Installation et configuration de Jenkins

Jenkins sur http://localhost:8080, plugins recommandés installés.

![Jenkins prêt](screenshots/01-jenkins-accueil.png)

Maven : **Manage Jenkins → Tools → Maven installations**, nom `maven`, installation automatique, version 3.9.6.

![Configuration de Maven](screenshots/02-maven-tool.png)

## 2. Création du pipeline

**New Item → `my project` → Pipeline**, avec « GitHub project » (URL du dépôt) et le déclencheur « GitHub hook trigger for GITScm polling ».

![Configuration du pipeline](screenshots/03-pipeline-config.png)

## 3. Premier build (Build Now)

Les 4 étapes sont vertes dans le Stage View.

![Stage View](screenshots/04-stage-view.png)

L'application répond sur http://localhost:8585/ :

![Application déployée](screenshots/05-app-8585.png)

## 4. ngrok et webhook GitHub

```powershell
ngrok config add-authtoken <AUTHTOKEN>
ngrok http 8080
```

![Tunnel ngrok](screenshots/06-ngrok.png)

Dans GitHub, **Settings → Webhooks** : Payload URL `https://<url-ngrok>/github-webhook/`, Content type `application/json`, événement *push*.

![Webhook GitHub](screenshots/07-webhook.png)

> L'authtoken ngrok est un secret : il n'apparaît pas dans ce dépôt. Avec le plan gratuit, l'URL ngrok change à chaque redémarrage, et il faut alors mettre à jour le webhook.

## 5. Test du déclenchement automatique

Modification du message dans `HelloController.java` (`"Hello from New Test :)"`), puis commit et push. Le webhook est livré (statut 200) et Jenkins lance un build tout seul.

![Livraison du webhook](screenshots/08-webhook-delivery.png)

![Build déclenché par le push](screenshots/09-build-auto.png)

![Nouveau message affiché](screenshots/10-app-nouveau-message.png)

## Conclusion

Un simple `git push` suffit maintenant à reconstruire et redéployer l'application : Jenkins orchestre le build Maven et le déploiement Docker, et ngrok permet à GitHub de joindre un Jenkins qui tourne en local.
