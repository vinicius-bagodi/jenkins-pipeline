pipeline {
    agent any
    tools {
        nodejs 'node16'
        'org.jenkinsci.plugins.docker.commons.tools.DockerTool' '477.v289085a_b_6896'
    }
    environment {
        NVD_API_KEY = credentials('nvd-api-key')
    }
    stages {
        stage("Test Docker"){
            steps {
                sh 'docker version'
            }
        }
        stage('Clone Repository') {
            steps {
                git url: 'https://github.com/vinicius-bagodi/Nodejs_MongoDB.git', branch: 'main'
            }
        }
        stage('Build'){
            steps {
                sh "npm install"
            }
        }
        stage('OWASP Test') {
            steps {
                dependencyCheck additionalArguments: """
                    -o './'
                    -s './'
                    -f 'ALL'
                    --prettyPrint
                    --nvdApiKey ${NVD_API_KEY}""", odcInstallation: 'OWASP Dependency-Check Vulnerabilities'
                dependencyCheckPublisher pattern: 'dependency-check-report.xml',
                    failedTotalCritical: 1,
                    failedTotalHigh: 1,
                    stopBuild: true
            }
        }
        stage('End Test') {
            steps {
                echo 'End test'
            }
        }
    }
}