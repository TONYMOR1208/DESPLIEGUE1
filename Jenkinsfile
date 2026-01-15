pipeline {
    agent any

    tools {
        nodejs "Node25"
        dockerTool 'Dockertool'
    }

    stages {
        stage('Verificar herramientas') {
            steps {
                sh '''
                    node -v
                    npm -v
                    docker --version
                    docker info >/dev/null
                '''
            }
        }

        stage('Construir Imagen Docker') {
            steps {
                sh 'docker build -t hola-mundo-node:latest .'
            }
        }

        stage('Ejecutar Contenedor Node.js') {
            steps {
                sh '''
                    docker stop hola-mundo-node || true
                    docker rm hola-mundo-node || true

                    docker run -d --name hola-mundo-node -p 3000:3000 hola-mundo-node:latest
                '''
            }
        }
    }
}
