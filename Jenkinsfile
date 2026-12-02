pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_IMAGE = 'hiepdh12/devops-lab8-app'
        CONTAINER_NAME = 'lab8-cd-production'
        APP_PORT = '3002'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t "$DOCKER_IMAGE:$BUILD_NUMBER" -t "$DOCKER_IMAGE:latest" .
                '''
            }
        }

        stage('Docker Scan') {
            steps {
                sh '''
                    image="$DOCKER_IMAGE:$BUILD_NUMBER"
                    test "$(docker image inspect --format '{{.Config.User}}' "$image")" = node
                    test "$(docker image inspect --format '{{if .Config.Healthcheck}}configured{{end}}' "$image")" = configured
                    echo "Image configuration checked: non-root user and health check."

                    if docker scout version >/dev/null 2>&1; then
                        docker scout quickview "$image"
                    else
                        echo "Docker Scout is not installed; vulnerability scan skipped."
                    fi
                '''
            }
        }

        stage('Push to Registry') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'c8d8ecb4-9d82-4602-923f-5afe9697f515',
                    usernameVariable: 'HUB_USER',
                    passwordVariable: 'HUB_TOKEN'
                )]) {
                    sh '''
                        set +x
                        DOCKER_CONFIG="$(mktemp -d)"
                        export DOCKER_CONFIG
                        trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                        printf '%s' "$HUB_TOKEN" | docker login --username "$HUB_USER" --password-stdin
                        docker push "$DOCKER_IMAGE:$BUILD_NUMBER"
                        docker push "$DOCKER_IMAGE:latest"
                        docker pull "$DOCKER_IMAGE:$BUILD_NUMBER"
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                        docker stop "$CONTAINER_NAME"
                        docker rm "$CONTAINER_NAME"
                    fi

                    docker run -d --name "$CONTAINER_NAME" \
                        -p "127.0.0.1:$APP_PORT:3000" "$DOCKER_IMAGE:$BUILD_NUMBER"
                '''
            }
        }

        stage('Verify Deploy') {
            steps {
                sh '''
                    for attempt in $(seq 1 30); do
                        state="$(docker inspect --format '{{.State.Health.Status}}' "$CONTAINER_NAME")"
                        if [ "$state" = healthy ]; then
                            docker exec "$CONTAINER_NAME" wget -q -O - http://127.0.0.1:3000/health
                            echo
                            docker exec "$CONTAINER_NAME" wget -q -O - http://127.0.0.1:3000/
                            echo
                            echo "CD PIPELINE SUCCESS - deployed $DOCKER_IMAGE:$BUILD_NUMBER"
                            exit 0
                        fi
                        sleep 2
                    done

                    docker logs --tail 30 "$CONTAINER_NAME"
                    echo "The deployed container did not become healthy." >&2
                    exit 1
                '''
            }
        }
    }
}
