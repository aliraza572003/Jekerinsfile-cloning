pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Compile Java') {
            steps {
                sh 'javac main.java'
            }
        }
        stage('Run Java') {
            steps {
                sh 'java main'
            }
        }
    }
}
