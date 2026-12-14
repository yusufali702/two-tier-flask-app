
pipeline {
    agent {label "dev"};

    stages {

        stage("Code") {
            steps {
                git url: "https://github.com/yusufali702/two-tier-flask-app.git",
                    branch: "master"
            }
        }

        stage("Build") {
            steps {
                sh "docker build -t two-tier-flask-app ."
            }
        }

        stage("Push to Docker Hub") {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "dockerhub",
                    usernameVariable: "dockerHubUser",
                    passwordVariable: "dockerHubPass"
                )]) {

                    sh '''
                        echo "$dockerHubPass" | docker login \
                        -u "$dockerHubUser" --password-stdin

                        docker tag two-tier-flask-app \
                        "$dockerHubUser/two-tier-flask-app:latest"

                        docker push \
                        "$dockerHubUser/two-tier-flask-app:latest"
                    '''
                }
            }
        }

        stage("Deploy") {
            steps {
                sh "docker compose up -d --build flask-app"
            }
        }
    }
}
