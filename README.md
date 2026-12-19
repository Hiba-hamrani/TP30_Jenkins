# TP 30 — Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

**Auteur :** Hibatalah Hamrani — 5IIR, EMSI Marrakech
**Cours :** Architecture Microservices — Pr. Lachgar

## Objectif

Automatiser la chaîne **GitHub → Jenkins → Maven → Docker** : à chaque `git push`, GitHub prévient Jenkins par un webhook (exposé sur Internet avec ngrok). Jenkins récupère alors le code, construit le projet Spring Boot, crée l'image Docker et relance le conteneur.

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
| `Jenkinsfile` | Pipeline pour Jenkins installé sous Windows (commandes `bat`) |
| `Jenkinsfile.linux` | Même pipeline pour Jenkins dans un conteneur Docker (commandes `sh`) |

## Le pipeline

| Étape | Commande | Rôle |
|---|---|---|
| Git Clone | `checkout` de `https://github.com/Hiba-hamrani/TP30_Jenkins.git` (branche `main`) | Récupère le code |
| Build | `mvn clean install` dans `POV-JAVA` | Compile, lance les tests, produit le jar |
| Create Docker Image | `docker build -t lachgar/pos .` | Construit l'image |
| Run | `docker rm -f test-pos` puis `docker run --name test-pos -d -p 8585:8282 lachgar/pos` | Remplace l'ancien conteneur par le nouveau |

Ajouts par rapport à l'énoncé :
- l'ancien conteneur `test-pos` est supprimé avant `docker run` : sans cela, le 2ᵉ build échoue parce que le nom est déjà utilisé ;
- `buildDiscarder` ne garde que les 10 derniers builds ;
- `deleteDir()` nettoie le workspace après chaque build.

## Mise en œuvre

### 1. Jenkins et Maven

- Jenkins sur http://localhost:8080, avec les plugins recommandés.
- **Manage Jenkins → Tools → Maven installations** : nom `maven` (le nom utilisé dans `tools { maven 'maven' }`), installation automatique, version 3.9.6.

### 2. Création du pipeline

- **New Item → `my project` → Pipeline**.
- Cocher **GitHub project** avec l'URL `https://github.com/Hiba-hamrani/TP30_Jenkins`.
- Build Triggers : cocher **GitHub hook trigger for GITScm polling**.
- Pipeline : coller le contenu de `Jenkinsfile`, ou choisir **Pipeline script from SCM** avec ce dépôt et le chemin `Jenkinsfile`.

### 3. Premier build

**Build Now** : le Stage View affiche les 4 étapes (Git Clone, Build, Create Docker Image, Run). L'application est ensuite accessible sur http://localhost:8585/ et affiche « Hello from spring boot application :) ».

### 4. ngrok et webhook GitHub

```powershell
ngrok config add-authtoken <AUTHTOKEN>
ngrok http 8080
```

- GitHub → **Settings → Webhooks → Add webhook** : Payload URL `https://<url-ngrok>/github-webhook/`, Content type `application/json`, événement *push*.
- Jenkins → **Manage Jenkins → System** : Jenkins URL = l'URL ngrok.

> L'authtoken ngrok est un secret : il ne doit pas apparaître dans le dépôt. Avec le plan gratuit, l'URL ngrok change à chaque redémarrage, et il faut alors mettre à jour le webhook.

### 5. Déclenchement automatique

Pour tester, on modifie le message de `HelloController.java` (par exemple `"Hello from New Test :)"`), puis on fait un commit et un push. GitHub envoie le webhook, Jenkins lance un nouveau build sans action manuelle, et http://localhost:8585/ affiche le nouveau message.

## Conclusion

Avec ce pipeline, un simple `git push` suffit à reconstruire et redéployer l'application : Jenkins orchestre le build Maven et le déploiement Docker, et ngrok permet à GitHub de joindre un Jenkins qui tourne en local.
