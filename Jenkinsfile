pipeline {
    agent any

    environment {
        HUB_USER    = 'nessrinesa'
        BACK_IMAGE  = 'sayarinessrine_4ssa7_gestionprojets'
        FRONT_IMAGE = 'sayarinessrine_4ssa7_gestionprojets_front'
        TAG         = '1.0.0'
        COMPOSE     = 'docker compose -p devops-appgestiondesprojets'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                dir('backend') {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -DskipTests -Dsonar.projectKey=4SSA7_Nessrine -Dsonar.projectName=4SSA7_Nessrine -Dsonar.host.url=http://localhost:9000 -Dsonar.token=$SONAR_TOKEN'
                    }
                }
            }
        }

        stage('Build Images Docker') {
            steps {
                sh '$COMPOSE build'
            }
        }

        stage('Push Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag $BACK_IMAGE:$TAG $HUB_USER/$BACK_IMAGE:$TAG
                        docker tag $FRONT_IMAGE:$TAG $HUB_USER/$FRONT_IMAGE:$TAG
                        docker push $HUB_USER/$BACK_IMAGE:$TAG
                        docker push $HUB_USER/$FRONT_IMAGE:$TAG
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '$COMPOSE up -d'
            }
        }
    }
}
