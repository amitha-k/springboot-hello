pipeline {

    agent { label 'worker-node' }

    tools {

        maven 'Maven3'
        jdk 'JDK21'

    }

    stages {

        stage('Git Checkout') {

            steps {

                git branch: 'master',
                url: 'https://github.com/amitha-k/springboot-hello.git'

            }

        }

        stage('Build Maven') {

            steps {

                sh 'mvn clean package'

            }

        }

             stage('SonarQube Scan') {

            steps {

                withSonarQubeEnv('sonarqube') {

                    sh '''
                    mvn sonar:sonar \
                    -Dsonar.projectKey=springboot-hello \
                    -Dsonar.projectName=springboot-hello
                    '''

                }

            }

        }


        stage('Upload to JFrog') {

            steps {

                sh '''
                jf rt upload \
                target/*.jar \
                springboot-local/
                '''

            }

        }

        stage('Deploy') {

            steps {

                sh '''
                pkill -f springboot-hello || true

                nohup java -jar target/*.jar \
                > app.log 2>&1 &
                '''

            }

        }

    }

}
