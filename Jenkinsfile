pipeline {
    agent any

    stages {
        stage('1. Checkout GitHub') {
            steps {
                checkout scm
                bat 'git log -n 3 --oneline'
            }
        }

        stage('2. Pruebas Unitarias') {
            steps {
                bat 'node --version && npm --version'
                bat 'npm ci'
                bat 'npm test'
            }
        }

        stage('3. Despliegue Docker Compose') {
            steps {
                bat '''
                    if not exist .env copy .env.example .env
                    docker compose up --build -d
                    docker compose ps
                '''
            }
        }

        stage('4. Verificacion Integral API-MySQL') {
            steps {
                bat '''
                    timeout /t 10 /nobreak > nul
                    curl.exe -s http://localhost:3000/health
                    echo.
                    docker compose exec -T api node scripts/verificar.js
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completado: pruebas unitarias, contenedores y CRUD verificados.'
        }
        failure {
            echo 'El pipeline fallo. Revisar Console Output y logs de Docker.'
        }
    }
}