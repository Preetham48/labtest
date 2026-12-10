
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'call "C:/Users/Student-A/Downloads/apache-maven-3.10.2-bin/apache-maven-3.10.2/bin/mvn.cmd" clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'call "C:/Users/Student-A/Downloads/apache-maven-3.10.2-bin/apache-maven-3.10.2/bin/mvn.cmd" test'
            }
        }

        stage('Package') {
            steps {
                bat 'call "C:/Users/Student-A/Downloads/apache-maven-3.10.2-bin/apache-maven-3.10.2/bin/mvn.cmd" package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'call "C:/Users/Student-A/Downloads/apache-maven-3.10.2-bin/apache-maven-3.10.2/bin/mvn.cmd" sonar:sonar'
                }
            }
        }
    }
}
