appVersion = ''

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
        stage('read the version') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    // echo "Parsed package.json: ${packageJson}"
                    env.appVersion = packageJson.version
                    echo "application version : ${env.appVersion}"
                }
                
            }
        }
        stage('Install Dependencies') {
            steps {
                sh """
                 npm install
                 ls -ltr
                 echo "application version: ${env.appVersion}"
                """
            }
        }
        stage('Build') {
            steps {
                sh """
                 zip -q -r backend.${env.appVersion}.zip * -x Jenkinsfile -x backend.${env.appVersion}.zip
                 ls -ltr
                """
            }
        }
    }
    post {
        always {
            echo 'I will always run'
            deleteDir()
        }
        success {
            echo 'I will run, when it is success'
        }
        failure {
            echo 'I will run, when it is failed'
        }
    }
}