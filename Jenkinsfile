pipeline {
    agent none

    tools {
        maven 'Maven'
    }

    stages {

        // STAGE 1: BUILD
        stage('Build') {
            agent {
                label 'buildagent'
            }

            steps {
                deleteDir()

                sh '''
                    git clone https://github.com/Shibil-Basith/maven-demo.git

                    cd maven-demo

                    mvn clean package

                    ls -l target/
                '''

                stash name: 'war-file',
                      includes: 'maven-demo/target/*.war'
            }
        }

        // STAGE 2: DEPLOY
        stage('Deploy') {
            agent {
                label 'deploymentagent'
            }

            steps {
                unstash 'war-file'

                sh '''
                    echo "Starting Deployment..."

                    sudo cp maven-demo/target/*.war /home/ubuntu/maven-demo/tomcat/webapps/

                    echo "Restarting Tomcat..."

                    /home/ubuntu/maven-demo/tomcat/bin/shutdown.sh || true

                    sleep 5

                    /home/ubuntu/maven-demo/tomcat/bin/startup.sh

                    echo "Deployment Successful!"
                '''
            }
        }
    }
}
