pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out CIMavenJenkins  project'
            }
        }

        stage('Build') {
            steps {
                dir('CIMavenJenkins') {
                    bat 'mvn clean compile'
                }
            }
        }

        stage('Test') {
            steps {
                dir('CIMavenJenkins') {
                    bat 'mvn test'
                }
            }
        }

        stage('Package') {
            steps {
                dir('CIMavenJenkins') {
                    bat 'mvn package'
                }
            }
        }
    }

    post {
        success {
            echo 'Build Successful!'
        }

        failure {
            echo 'Build Failed!'
        }
    }
}