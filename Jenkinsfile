// TP 30 - Pipeline CI/CD : GitHub -> Maven -> image Docker -> conteneur
// Version Windows (Jenkins installé sur Windows, commandes "bat"), comme dans l'énoncé.
pipeline {
    agent any

    tools {
        maven 'maven'   // nom donné dans Manage Jenkins > Tools > Maven installations
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))   // garder seulement les 10 derniers builds
    }

    stages {
        stage('Git Clone') {
            steps {
                script {
                    checkout([$class: 'GitSCM',
                              branches: [[name: 'main']],
                              userRemoteConfigs: [[url: 'https://github.com/Hiba-hamrani/TP30_Jenkins.git']]])
                }
            }
        }
        stage('Build') {
            steps {
                dir('POV-JAVA') {
                    bat 'mvn clean install'
                }
            }
        }
        stage('Create Docker Image') {
            steps {
                dir('POV-JAVA') {
                    bat 'docker build -t lachgar/pos .'
                }
            }
        }
        stage('Run') {
            steps {
                script {
                    // supprime l'ancien conteneur s'il existe (sinon docker run échoue)
                    bat(script: 'docker rm -f test-pos', returnStatus: true)
                    bat 'docker run --name test-pos -d -p 8585:8282 lachgar/pos'
                }
            }
        }
    }

    post {
        always {
            deleteDir()   // nettoie le workspace après chaque build
        }
    }
}
