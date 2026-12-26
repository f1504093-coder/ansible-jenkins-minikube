pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('Deploy Pod') {
            steps {
                sh '''
                ssh -o StrictHostKeyChecking=accept-new ubuntu@172.31.22.234 "rm -rf app && git clone https://github.com/f1504093-coder/ansible-jenkins-minikube.git app && cd app && ansible-playbook -i inventory.ini playbook.yml"
                '''
            }
        }
    }
}
