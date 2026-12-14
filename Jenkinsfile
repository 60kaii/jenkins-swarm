pipeline {
    agent { label 'docker-agent' }
    environment {
        DOCKER_HUB_USER = '60kaiii'
        BACKEND_IMAGE = '60kaiii/crudback'
        DB_IMAGE = '60kaiii/crudmysql'
        STACK_NAME = 'app'
        MANAGER_IP = '192.168.0.1'
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -f php.Dockerfile . -t ${BACKEND_IMAGE}:${BUILD_NUMBER} -t ${BACKEND_IMAGE}:latest'
                sh 'docker build -f mysql.Dockerfile . -t ${DB_IMAGE}:${BUILD_NUMBER} -t ${DB_IMAGE}:latest'
            }
        }
        stage('Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
                    sh 'docker push ${BACKEND_IMAGE}:${BUILD_NUMBER}'
                    sh 'docker push ${BACKEND_IMAGE}:latest'
                    sh 'docker push ${DB_IMAGE}:${BUILD_NUMBER}'
                    sh 'docker push ${DB_IMAGE}:latest'
                }
            }
        }
        stage('Deploy Canary') {
            steps {
                sh 'docker stack deploy -c docker-compose_canary.yaml canary'
                sh 'sleep 20'
            }
        }
        stage('Test Canary') {
            steps { sh 'curl -f http://${MANAGER_IP}:8081/ || exit 1' }
        }
        stage('Promote to Production') {
            steps {
                sh 'docker service update --force ${STACK_NAME}_web-server'
                sh 'sleep 20'
            }
        }
        stage('Final Check') {
            steps { sh 'curl -f http://${MANAGER_IP}:8080/ || exit 1' }
        }
    }
    post {
        failure { sh 'docker stack rm canary || true' }
        always  { sh 'docker stack rm canary || true' }
    }
}
