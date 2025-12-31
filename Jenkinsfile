pipeline {
    agent any

    tools {
        // Make sure JDK and Maven are configured in Jenkins Global Tool Configuration
        jdk 'OpenJDK-17'
        maven 'Maven-3.9'
    }

    stages {
        stage('Checkout') {
            steps {
                // Pull code from Git
                git url: 'https://github.com/your-username/JavaApp.git', branch: 'main'
            }
        }

        stage('Build') {
            steps {
                // Compile & package the Java app
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                // Run unit tests
                sh 'mvn test'
            }
        }

        stage('Archive Artifact') {
            steps {
                // Archive the JAR file
                archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: false
            }
        }

        stage('Run Application') {
            steps {
                // Run the Java application
                sh 'java -cp target/JavaApp-1.0-SNAPSHOT.jar Main'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished!'
        }
    }
}
