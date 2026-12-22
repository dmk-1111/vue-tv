pipeline {
    // Where to execute
    agent any

    // Control stage and steps for work
    stages {
        stage('build') {
            steps {
                echo 'Building the application...'

                script {
                    def x = 3 > 2 ? 'Yes!!!' : 'No'
                    echo x
                }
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
