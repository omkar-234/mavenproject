pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/omkar-234/mavenproject.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

    }
}