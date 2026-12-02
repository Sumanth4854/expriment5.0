pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t sumanth4854/demoobook:v3 .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub_credentials',
                    usernameVariable: 'USERNAME', passwordVariable: 'PASSWORD')]) {
                    bat 'docker login -u %USERNAME% -p %PASSWORD%'
                    bat 'docker push sumanth4854/demoobook:v3'
                }
            }
        }

       stage('Run Container') {
    steps {
        bat 'docker rm -f demoobook || exit 0'
        bat 'docker run -d --name demoobook -p 9091:80 sumanth4854/demoobook:v3'
    }
}

    }
}
