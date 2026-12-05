# TP JenkinsPipeLine – Adam Asaas

**EMSI Tanger · 5DDSIT · Élément de module DevOps · Pr. Kouissi Mohamed**

Ce dépôt contient un petit projet Java (Maven) et le **Jenkinsfile** du pipeline Jenkins qui le récupère depuis GitHub, le compile, le teste et l'exécute.

Rapport : [`Rapport-TPPipeLine-AsaasAdam.pdf`](Rapport-TPPipeLine-AsaasAdam.pdf)

## Contenu du dépôt

```
TPPipeLine-AsaasAdam/
├── Jenkinsfile                  # le pipeline Jenkins (pipeline as code)
├── maven/
│   ├── pom.xml                  # configuration Maven (artefact maven-1.1.1-SNAPSHOT.jar)
│   └── src/main/java/maven/
│       └── Hello.java           # le programme Java
├── captures/                    # captures d'exécution du pipeline
└── Rapport-TPPipeLine-AsaasAdam.pdf
```

## Environnement

| Élément | Version |
|---|---|
| Jenkins | 2.528.2 (JDK 21), dans un conteneur Docker |
| Agent du pipeline | image Docker `my-maven-git` : Maven 3.9.9, Java 17, Git 2.43 |
| Moteur Docker | Docker Desktop (le socket `/var/run/docker.sock` est monté dans le conteneur Jenkins) |

L'image de l'agent est construite avec ce Dockerfile :

```dockerfile
FROM maven:3.9.9-eclipse-temurin-17
RUN apt-get update && apt-get install -y git && rm -rf /var/lib/apt/lists/*
```

## Le Jenkinsfile

```groovy
pipeline {
    agent {
        docker {
            image 'my-maven-git:latest'
            args '-v maven-repo:/root/.m2'
        }
    }
    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                checkout scm
            }
        }
        stage('Debug Git') {
            steps {
                sh 'pwd'
                sh 'ls -la'
                sh 'git status || echo "NO GIT REPO"'
            }
        }
        stage('Build & Test') {
            steps {
                dir('maven') {
                    sh 'mvn clean test package'
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }
        stage('Run') {
            steps {
                dir('maven') {
                    sh 'java -jar target/maven-1.1.1-SNAPSHOT.jar'
                }
            }
        }
    }
}
```

| Stage | Rôle |
|---|---|
| **Checkout** | Vide le workspace et récupère le code de ce dépôt (`checkout scm`) |
| **Debug Git** | Affiche le dossier de travail et l'état du dépôt Git (contrôle) |
| **Build & Test** | Compile, lance les tests et crée le jar (`mvn clean test package`), puis archive le jar dans Jenkins |
| **Run** | Exécute le jar généré |

`agent { docker { ... } }` : le pipeline s'exécute dans un conteneur `my-maven-git` créé pour le build et supprimé à la fin. Jenkins n'a donc pas besoin d'avoir Maven installé.

## Configuration du job Jenkins

- **Type :** Pipeline
- **Definition :** Pipeline script from SCM
- **SCM :** Git, `https://github.com/AdamAsaas1/TPPipeLine-AsaasAdam.git`, branche `*/main`
- **Script Path :** `Jenkinsfile`

Jenkins lit donc le Jenkinsfile **directement dans ce dépôt**. Le pipeline est versionné avec le code.

## Captures d'exécution

### 1. Le job après le build : succès et artefact archivé
![Job Jenkins](captures/01-job-pipeline.png)

### 2. Les stages du pipeline (Pipeline Overview)
Les stages Checkout SCM, Checkout, Debug Git, Build & Test et Run sont tous réussis. Le stage Run affiche la sortie du programme.

![Stages du pipeline](captures/02-stages-pipeline.png)

### 3. Début de la console : le Jenkinsfile est récupéré depuis GitHub
`Obtained Jenkinsfile from git https://github.com/AdamAsaas1/TPPipeLine-AsaasAdam.git`

![Console - début](captures/03-console-debut.png)

### 4. Compilation Maven : BUILD SUCCESS
Le projet compile sans erreur et le jar `maven-1.1.1-SNAPSHOT.jar` est généré, puis exécuté.

![Maven BUILD SUCCESS](captures/05-maven-build-success.png)

### 5. Fin de la console : exécution du jar et Finished: SUCCESS
Le conteneur agent est arrêté et supprimé à la fin du build.

![Console - fin](captures/04-console-fin.png)

## Résultat

```
[INFO] BUILD SUCCESS
+ java -jar target/maven-1.1.1-SNAPSHOT.jar
Hello DevOps - TP JenkinsPipeLine - Adam Asaas
Finished: SUCCESS
```
