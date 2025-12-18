pipeline {
    // Starts declarative Jenkins pipeline

    agent any
    // Pipeline can run on any available Jenkins node/agent

    tools {
        maven 'MAVEN'
        // Uses Maven installation named "MAVEN" configured in Jenkins
        // Required to build Java application

        jdk 'JAVA'
        // Uses JDK installation named "JAVA"
        // Required to compile and run Java code
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/your-username/java-app.git'
                // Pulls source code from GitHub repository
                // Gets application code + Jenkinsfile from main branch
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
                // clean → removes old build files
                // package → compiles code and creates JAR file in target folder
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
                // Runs unit test cases
                // If tests fail, pipeline will fail
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: '**/target/*.jar'
                // Stores generated JAR file as Jenkins artifact
                // Helps in download, rollback, or deployment
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application build successful'
                // Placeholder deployment step
                // Used to confirm build completion
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully'
            // Message shown when all stages pass
        }

        failure {
            echo 'Pipeline failed'
            // Message shown if any stage fails
        }
    }
}
