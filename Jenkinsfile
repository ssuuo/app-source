pipeline {
  agent {
    kubernetes {
      label 'kaniko-build'
      defaultContainer 'jnlp'
      yaml """
apiVersion: v1
kind: Pod
spec:
  hostAliases:
  - ip: "172.18.0.2"
    hostnames:
    - "harbor.local"
  containers:
  - name: kaniko
    image: gcr.io/kaniko-project/executor:v1.23.2-debug
    tty: true
    command:
    - /busybox/busybox
    - sh
    - -c
    - tail -f /dev/null
    volumeMounts:
    - name: kaniko-cache
      mountPath: /kaniko/cache
  - name: tools
    image: alpine:3.20
    tty: true
    command:
    - /bin/sh
    - -c
    - tail -f /dev/null
  volumes:
  - name: kaniko-cache
    emptyDir: {}
"""
    }
  }

  environment {
    REGISTRY      = 'harbor.local:30443'
    IMAGE_REPO    = 'myapp/my-service'
    GITOPS_REPO   = 'https://github.com/yourorg/app-manifests.git'  // 🏷️
    GITOPS_BRANCH = 'main'
    MANIFEST_FILE = 'manifests/deployment.yaml'
    REPO_PULL     = "${REGISTRY}/${IMAGE_REPO}"
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            credentialsId: 'github-token',  // 🏷️
            url: 'https://github.com/yourorg/app-source.git'  // 🏷️
        script {
          env.SHORT_SHA = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
          env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.SHORT_SHA}"
          env.DEST      = "${env.REPO_PULL}:${env.IMAGE_TAG}"
          echo "IMAGE_TAG=${env.IMAGE_TAG}"
        }
      }
    }

    stage('Build & Push to Harbor') {
      steps {
        container('kaniko') {
          withCredentials([usernamePassword(
            credentialsId: 'harbor-robot-credentials',  // 🏷️
            usernameVariable: 'HUSER',
            passwordVariable: 'HPASS'
          )]) {
            sh '''
              set -eux

              mkdir -p /kaniko/.docker

              AUTH_B64=$(printf "%s:%s" "${HUSER}" "${HPASS}" | base64 | tr -d '\n')

              printf '{
                "auths": {
                  "%s": {
                    "auth": "%s"
                  }
                }
              }\n' "${REGISTRY}" "${AUTH_B64}" > /kaniko/.docker/config.json

              /kaniko/executor \
                --dockerfile Dockerfile \
                --context ${PWD} \
                --destination ${DEST} \
                --cache=true \
                --skip-tls-verify
            '''
          }
        }
      }
    }

    stage('Update Manifest') {
      steps {
        container('tools') {
          withCredentials([usernamePassword(
            credentialsId: 'github-token',  // 🏷️
            usernameVariable: 'GUSER',
            passwordVariable: 'GTOKEN'
          )]) {
            sh '''
              set -eux
              apk add --no-cache git

              git config --global user.name "jenkins-bot"
              git config --global user.email "jenkins-bot@local"

              rm -rf gitops && mkdir gitops && cd gitops

              git clone "https://${GUSER}:${GTOKEN}@${GITOPS_REPO#https://}" .
              git checkout ${GITOPS_BRANCH}

              sed -i "s|image:.*|image: ${DEST}|" ${MANIFEST_FILE}

              git add ${MANIFEST_FILE}
              git commit -m "update image to ${DEST}" || echo "no changes"
              git push origin ${GITOPS_BRANCH}
            '''
          }
        }
      }
    }
  }

  post {
    always {
      echo 'Pipeline completed!'
    }
    success {
      echo "✅ Built and pushed ${env.DEST}"
    }
    failure {
      echo "❌ Pipeline failed!"
    }
  }
}