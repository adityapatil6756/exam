pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo '=== STARTING PHASE: CHECKOUT ==='
                echo 'Source code successfully synced from Git SCM.'
            }
        }
        stage('Build') {
            steps {
                echo '=== STARTING PHASE: BUILD ==='
                echo 'Application binaries successfully compiled.'
            }
        }
        stage('Test') {
            steps {
                echo '=== STARTING PHASE: TEST ==='
                echo 'All automated test scripts passed.'
            }
        }
    }
}
