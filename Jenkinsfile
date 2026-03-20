pipeline {
    agent any

    environment {
        HARBOR_URL        = 'harbor.local:30443'
        HARBOR_PROJECT    = 'myapp'
        IMAGE_NAME        = 'my-service'
        HARBOR_CREDENTIAL = 'harbor-robot-credentials'
        GIT_MANIFEST_REPO = 'https://github.com/ssuuo/app-manifests.git'
        GIT_CREDENTIAL    = 'github-token'
        MANIFEST_PATH     = 'manifests/deployment.yaml'
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: "${GIT_CREDENTIAL}",
                    url: "${env.GIT_URL}"
            }
        }

        stage('Build') {
            steps {
                sh './gradlew build -x test'
            }
        }

        stage('Docker Build & Push') {
            steps {
                script {
                    def imageTag = "${BUILD_NUMBER}"
                    def fullImage = "${HARBOR_URL}/${HARBOR_PROJECT}/${IMAGE_NAME}:${imageTag}"

                    withCredentials([usernamePassword(
                        credentialsId: "${HARBOR_CREDENTIAL}",
                        usernameVariable: 'HARBOR_USER',
                        passwordVariable: 'HARBOR_PASS'
                    )]) {
                        sh """
                            docker login ${HARBOR_URL} -u \${HARBOR_USER} -p \${HARBOR_PASS}
                            docker build -t ${fullImage} .
                            docker push ${fullImage}
                        """
                    }
                    env.IMAGE_TAG = imageTag
                }
            }
        }

        stage('Update Manifest') {
            steps {
                script {
                    withCredentials([string(
                        credentialsId: "${GIT_CREDENTIAL}",
                        variable: 'GIT_TOKEN'
                    )]) {
                        sh """
                            git clone https://\${GIT_TOKEN}@github.com/yourorg/app-manifests.git
                            cd app-manifests
                            sed -i 's|image:.*|image: ${HARBOR_URL}/${HARBOR_PROJECT}/${IMAGE_NAME}:${env.IMAGE_TAG}|' ${MANIFEST_PATH}
                            git config user.email "jenkins@cicd.local"
                            git config user.name "Jenkins"
                            git add .
                            git commit -m "Update image tag to ${env.IMAGE_TAG}"
                            git push
                        """
                    }
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}