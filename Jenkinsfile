pipeline {
    agent any

    environment {
        IMAGE_NAME = 'vehiculos-app'
        CONTAINER_NAME = 'vehiculos-app'
        MYSQL_CONTAINER = 'mysql-vehiculos'
    }

    stages {
        stage('Clonar Repositorio') {
            steps {
                echo 'Clonando repositorio desde GitHub...'
                checkout scm
            }
        }

        stage('Compilar Proyecto') {
            steps {
                echo 'Compilando proyecto con Maven...'
                sh 'chmod +x mvnw'
                sh './mvnw clean package -DskipTests'
            }
        }

        stage('Iniciar MySQL') {
            steps {
                echo 'Verificando contenedor MySQL...'
                sh '''
                    if [ $(docker ps -q -f name=${MYSQL_CONTAINER}) ]; then
                        echo "MySQL ya está corriendo"
                    elif [ $(docker ps -aq -f name=${MYSQL_CONTAINER}) ]; then
                        docker start ${MYSQL_CONTAINER}
                        echo "MySQL reiniciado"
                    else
                        docker run -d --name ${MYSQL_CONTAINER} \
                            -e MYSQL_ROOT_PASSWORD=root123 \
                            -e MYSQL_DATABASE=Sucursal \
                            -p 3306:3306 mysql:8.0
                        echo "MySQL creado"
                    fi
                    sleep 10
                '''
            }
        }

        stage('Construir Imagen Docker') {
            steps {
                echo 'Construyendo imagen Docker...'
                sh 'docker build -t ${IMAGE_NAME} .'
            }
        }

        stage('Desplegar Contenedor') {
            steps {
                echo 'Desplegando contenedor...'
                sh '''
                    if [ $(docker ps -q -f name=${CONTAINER_NAME}) ]; then
                        docker stop ${CONTAINER_NAME}
                        docker rm ${CONTAINER_NAME}
                    elif [ $(docker ps -aq -f name=${CONTAINER_NAME}) ]; then
                        docker rm ${CONTAINER_NAME}
                    fi
                    docker run -d --name ${CONTAINER_NAME} \
                        -p 8080:8080 \
                        --link ${MYSQL_CONTAINER}:mysql \
                        ${IMAGE_NAME}
                    echo "Contenedor desplegado exitosamente"
                '''
            }
        }

        stage('Verificar Despliegue') {
            steps {
                echo 'Verificando que la aplicación responde...'
                sh 'sleep 20 && docker ps | grep ${CONTAINER_NAME}'
            }
        }
    }

    post {
        success {
            echo 'Pipeline ejecutado exitosamente. Aplicación desplegada.'
        }
        failure {
            echo 'Pipeline falló. Revisar logs.'
        }
    }
}
