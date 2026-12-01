pipeline {
    agent any

    tools {
        jdk 'jdk21'
        maven 'maven'
    }

    environment {
        IMAGE_NAME = "allanur1906/cicd"
        IMAGE_TAG = "latest"
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/awanmbandi/realworld-cicd-pipeline-project.git'
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
                        -Dsonar.projectKey=realworld-cicd-pipeline-project \
                        -Dsonar.projectName=realworld-cicd-pipeline-project
                    '''
                }
            }
        }

        stage('OWASP Scan') {
            steps {
                dependencyCheck(
                    additionalArguments: '--scan ./',
                    odcInstallation: 'DP'
                )

                dependencyCheckPublisher(
                    pattern: '**/dependency-check-report.xml'
                )
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean install -DskipTests=true'
            }
        }

        stage('Verify WAR') {
            steps {
                sh '''
                    echo "===== WAR Files ====="
                    find . -name "*.war"

                    echo "===== webapp/target ====="
                    ls -lah webapp/target || true
                '''
            }
        }

        stage('Create Dockerfile') {
            steps {
                writeFile file: 'Dockerfile', text: '''
FROM tomcat:9.0-jdk21-temurin

RUN rm -rf /usr/local/tomcat/webapps/*

COPY webapp/target/webapp.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080

CMD ["catalina.sh","run"]
'''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker version
                    cat Dockerfile
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        docker logout
                    '''
                }
            }
        }

        stage('Trigger CD Pipeline') {
            steps {
                build job: 'CD', wait: true
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed.'
        }

        always {
            cleanWs()
        }
    }
}

