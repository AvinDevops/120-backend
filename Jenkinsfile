pipeline {
    agent {
        label 'AGENT-1'
    }
    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        ansiColor('Xterm')
    }
    stages {
        stage('test') {
            steps {
                sh """
                 echo "this is test"
                 ls -ltr
                """
            }
        }
        stage('Install Dependencies') {
            steps {
                sh """
                 npm install
                 ls -ltr
                """
            }
        }
    }
    post {
        always {
            echo 'I will always run'
            // deleteDir()
        }
        success {
            echo 'I will run, when it is success'
        }
        failure {
            echo 'I will run, when it is failed'
        }
    }
}