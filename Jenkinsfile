pipeline {
    // Where to execute
    agent any

    // Control stage and steps for work
    stages {
        stage('build') {
            steps {
                echo 'Building the application...'

                script {
                    def x = 1 > 2 ? 'Yes.' : 'No.'
                    echo x
                }
            }
        }
        stage('test') {
            steps {
                echo 'Running tests...'

                script {
                    def x = 2 == 2 ? 'Equal.' : 'Not Equal.'
                    echo x
                }
            }
        }
        stage('deploy') {
            steps {
                echo "Deploying to application..."
            }
        }
    }
}
