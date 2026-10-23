pipeline {
    agent any

    tools {
        maven 'Maven-3.8.7'
        jdk 'JDK-21'
    }

    environment {
        APP_NAME = 'employee-management-app'
        IMAGE_NAME = 'employee-management-app'
        DB_NAME = 'employee-management-db'
        DOCKER_NETWORK = 'employee-management_emp-network'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/akshuk92/employee-management.git'
            }
        }

        stage('Verify Environment') {
            steps {
                sh '''
                    echo "===== JAVA ====="
                    java -version

                    echo "===== MAVEN ====="
                    mvn -version

                    echo "===== DOCKER ====="
                    docker --version
                '''
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    echo "Checking Docker network..."
                    docker network inspect ${DOCKER_NETWORK}

                    echo "Checking database container..."
                    docker inspect ${DB_NAME}

                    echo "Removing old application container..."
                    docker rm -f ${APP_NAME} || true

                    echo "Deploying new application container..."
                    docker run -d \
                      --name ${APP_NAME} \
                      --restart unless-stopped \
                      --network ${DOCKER_NETWORK} \
                      -p 8081:8080 \
                      -e SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/employee_db \
                      -e SPRING_DATASOURCE_USERNAME=emp_user \
                      -e SPRING_DATASOURCE_PASSWORD=emp_pass123 \
                      -e SPRING_DATASOURCE_DRIVER_CLASS_NAME=com.mysql.cj.jdbc.Driver \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Waiting for application startup..."
                    sleep 45

                    echo "Checking container status..."
                    docker ps -a --filter "name=${APP_NAME}"

                    if [ "$(docker inspect -f '{{.State.Running}}' ${APP_NAME})" != "true" ]; then
                        echo "Application container is not running."
                        docker logs --tail 100 ${APP_NAME}
                        exit 1
                    fi

                    echo "Checking employee API..."
                    curl --retry 10 \
                         --retry-delay 3 \
                         --retry-connrefused \
                         --fail \
                         --show-error \
                         http://localhost:8081/api/v1/employees

                    echo "Deployment verification successful."
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${APP_NAME} build #${env.BUILD_NUMBER} deployed."
        }

        failure {
            echo "FAILED: Check the stage logs in Jenkins Console Output."
        }

        always {
            echo "Pipeline execution completed."
        }
    }
}
