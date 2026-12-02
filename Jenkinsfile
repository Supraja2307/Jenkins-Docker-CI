pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "supp"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t ${local-registry}/${supp}:${1} -t ${local-registry}/${supp}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${local-registry}/${supp}:${1}"
                bat "docker push ${local-registry}/${supp}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${local-registry}/${supp}:${1} is available locally and in the registry."
        }
    }
}
