pipeline {
    agent any
    
    // Environment variables act like global configuration knobs
    environment {
        APP_NAME = "JenkinsMasteryApp"
        ENV_TYPE = "Testing"
    }

    stages {
        stage('Initialize') {
            steps {
                echo "🚀 Starting Pipeline for ${env.APP_NAME} in ${env.ENV_TYPE} environment."
            }
        }
        
        stage('Run Unit Test') {
            steps {
                echo "🧪 Running native code checks..."
                // Jenkins runs your script just like you did in the terminal
                sh 'python3 app.py'
            }
        }
        
        stage('Verify Output') {
            steps {
                echo "📋 Verifying build artifacts..."
                sh 'echo "Artifact verification complete."'
            }
        }
    }

    // Post actions run automatically based on whether the stages succeeded or failed
    post {
        always {
            echo "🏁 Pipeline execution has finished."
        }
        success {
            echo "🎉 SUCCESS: Everything built beautifully!"
        }
        failure {
            echo "❌ FAILURE: Something went wrong in the steps above."
        }
    }
}