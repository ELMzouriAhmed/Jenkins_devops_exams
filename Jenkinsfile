pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_USER = 'elmzouri'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
        COMPOSE_PROJECT = "exam-${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validation') {
            steps {
                sh '''
                    docker --version
                    docker compose version
                    helm version
                    docker compose -f docker-compose.yml \
                        -f docker-compose.ci.yml config --quiet
                    helm lint charts/ -f charts/values-movie.yaml
                    helm lint charts/ -f charts/values-cast.yaml
                '''
            }
        }

        stage('Docker Compose - Tests') {
            steps {
                sh '''
                    docker compose -p "$COMPOSE_PROJECT" \
                        -f docker-compose.yml \
                        -f docker-compose.ci.yml \
                        up -d --build

                    for i in $(seq 1 30); do
			if curl -fsS http://localhost:18080/api/v1/movies/docs >/dev/null \
			   && curl -fsS http://localhost:18080/api/v1/casts/docs >/dev/null; then
                            echo "Les deux API répondent correctement."
                            break
                        fi

                        if [ "$i" -eq 30 ]; then
                            echo "Échec des tests API."
                            docker compose -p "$COMPOSE_PROJECT" \
                                -f docker-compose.yml \
                                -f docker-compose.ci.yml logs
                            exit 1
                        fi

                        sleep 3
                    done
                '''
            }
        }

        stage('Build et Push Docker Hub') {
            steps {
                sh '''
                    docker build -t "$DOCKERHUB_USER/movie-service:$IMAGE_TAG" \
                        -t "$DOCKERHUB_USER/movie-service:latest" ./movie-service

                    docker build -t "$DOCKERHUB_USER/cast-service:$IMAGE_TAG" \
                        -t "$DOCKERHUB_USER/cast-service:latest" ./cast-service
                '''

                withCredentials([
                    string(credentialsId: 'DOCKER_HUB_PASS',
                           variable: 'DOCKER_HUB_PASS')
                ]) {
                    sh '''
                        echo "$DOCKER_HUB_PASS" | docker login \
                            --username "$DOCKERHUB_USER" --password-stdin

                        docker push "$DOCKERHUB_USER/movie-service:$IMAGE_TAG"
                        docker push "$DOCKERHUB_USER/movie-service:latest"
                        docker push "$DOCKERHUB_USER/cast-service:$IMAGE_TAG"
                        docker push "$DOCKERHUB_USER/cast-service:latest"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy DEV') {
            steps {
                deployToNamespace('dev')
            }
        }

        stage('Deploy QA') {
            steps {
                deployToNamespace('qa')
            }
        }

        stage('Deploy STAGING') {
            steps {
                deployToNamespace('staging')
            }
        }

        stage('Approval et Deploy PROD') {
          when {
             expression {
                return env.GIT_BRANCH == 'origin/master' ||
                       env.GIT_BRANCH == 'refs/remotes/origin/master' ||
                       env.BRANCH_NAME == 'master'
                   }
                }
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: 'Autoriser le déploiement en production ?',
                          ok: 'Déployer en PROD'
                }

                deployToNamespace('prod')
            }
        }
    }

    post {
        always {
            sh '''
                docker compose -p "$COMPOSE_PROJECT" \
                    -f docker-compose.yml \
                    -f docker-compose.ci.yml \
                    down --remove-orphans || true
            '''
        }
    }
}

def deployToNamespace(String targetNamespace) {
    withCredentials([
        file(credentialsId: 'config', variable: 'KUBECONFIG')
    ]) {
        sh """
            set -e

            helm upgrade --install movie-service charts/ \
                --namespace ${targetNamespace} \
                --create-namespace \
                -f charts/values-movie.yaml \
                --set image.tag=${IMAGE_TAG} \
                --wait --timeout 5m

            helm upgrade --install cast-service charts/ \
                --namespace ${targetNamespace} \
                --create-namespace \
                -f charts/values-cast.yaml \
                --set image.tag=${IMAGE_TAG} \
                --wait --timeout 5m

            echo "Sucsses deply in  ${targetNamespace}"
        """
    }
}
