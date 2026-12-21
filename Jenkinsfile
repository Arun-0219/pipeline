pipeline {
    agent any

    stages {
        stage('checkout source code') {
            steps {
                echo 'pulling code from Git '
                checkout scm
            }
        }

        stage('build & execute script') {
            steps {
                echo 'running first.py'
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" first.py'
        }
       }

        stage('code stability check') {
            steps {
                echo 'verifying pipeline execution...'
                bat 'echo "python script executed successfully!"'
            }
    }
    }

    post {
        success {
            echo 'SUCCESS:  Pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: pipeline failed check build logs.'
    }
}
}
