@Library('ci-jenkins-shared-library') _

import opstree.ci.templates.jenkins_user_provision_ci

pipeline {
    agent any

    stages {
        stage('Run Jenkins User Provisioning') {
            steps {
                script {
                    def config = [
                        jenkinsUrl : "http://localhost:8080",
                        adminUser  : "anuj",
                        adminCreds : "jenkins-admin-token",
                        smtpCreds  : "smtp-creds",
                        csvPath    : "users.csv"
                    ]

                    new jenkins_user_provision_ci(this, config).execute()
                }
            }
        }
    }
}
