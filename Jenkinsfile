pipeline {
    agent any

    stages {

        stage('Clone GitHub Repository') {
            steps {
                git 'https://github.com/kaverikadamm/DockerJenkinsApp.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t javajenkinsapp:v1 .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run --name java-container javajenkinsapp:v1'
            }
        }
    }
}