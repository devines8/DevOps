pipeline {
    agent any

    stages {
        stage('Prepare environment') {
            steps {
                git branch: 'fix/lr3/ansible', url: 'https://github.com/devines8/DevOps.git'
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'playbook.yml',
                        inventory: 'inventory/stend1/hosts',
                        credentialsId: 'lab-ubuntu',
                        hostKeyChecking: true,
                        tags: 'deploy'
                    )
                }
            }
        }

        stage('Start applications') {
            steps {
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'playbook.yml',
                        inventory: 'inventory/stend1/hosts',
                        credentialsId: 'lab-ubuntu',
                        hostKeyChecking: true,
                        tags: 'start'
                    )
                }
            }
        }
    }
}
