pipeline {
    // Where to execute
    agent any

    // Control stage and steps for work
    stages {
        stage('build') {
            steps {
                echo 'Building the application...'
            }
        }
        stage('test') {
            steps {
                echo 'Running tests...'
            }
        }
        stage('deploy') {
            steps {
                echo "Deploying to ..."
            }
        }
    }
}
