pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven'
    }

    stages {
        stage('Validate') {
            steps {
                sh 'mvn validate'
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn clean package'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
        }
    }
}