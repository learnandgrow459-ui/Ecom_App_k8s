pipeline{
    agent any
    tools {
        jdk 'jdk21'
        maven 'maven'
    }
    environment {
        SCANNER_HOME = tool 'sonar-scanner'
        DOCKER_IMAGE = "nidhi2425/k8s_ecom:latest"
    }
    stages {
        stage('Git Checkout') {
            steps{

            git url: 'https://github.com/learnandgrow459-ui/Ecom_App_k8s.git' , branch: 'master'
            }
        }
        stage (' Compile Code') {
            steps {
               sh 'mvn clean compile'
            }
        }
        stage ('Run Tests') {
            steps {
              sh 'mvn test -Dmaven.test.failure.ignore=true -DskipTests=true'
              junit allowEmptyResults: true , testResults: '**/target/surefire-reports/*.xml'
            }
        }
        stage ('File System Scan') {
            steps {
            sh 'trivy fs --format table -o trivy-fs-report.html .'
            }
        }
        stage ('Static Code Analysis') {
            steps {
                withSonarQubeEnv( 'sonar') {
                  sh '''
                  ${SCANNER_HOME}/bin/sonar-scanner \
                  -Dsonar.projectName=Ecommerce \
                  -Dsonar.projectKey=Ecommerce \
                  -Dsonar.java.binaries=target/classes
                  '''
                }
            }
        }
        stage ('Build Application Code') {
            steps {
                sh 'mvn package -DskipTests=true'
            }
        }

        stage ('Publish to nexus') {
            steps {
                withMaven (globalMavenSettingsConfig: 'maven-setting' , jdk:'jdk21', maven: 'maven') {
                    sh 'mvn deploy -DskipTests=true'
                }
            }
        }
        stage ('Build Docker Image') {
            steps {
                withDockerRegistry (credentialsId: 'dockercred', url: '') {
                sh 'docker build -t ${DOCKER_IMAGE} .'
                }
            }
        }

        stage ('Scan Docker Image') {
            steps {
                sh 'trivy image --format table -o trivy-image-report.html ${DOCKER_IMAGE}'
                archiveArtifacts artifacts: 'trivy-image-report.html, trivy-fs-report.html', fingerprint: true
            }
        }
        stage ('Push Docker Image') {
            steps {
                withDockerRegistry (credentialsId: 'dockercred', url: '') {
                    sh 'docker push ${DOCKER_IMAGE}'
                }
            }
        }
        stage ('Deploy to container') {
            steps {
                script {
                    sh 'docker stop ecommerce-container || true && docker rm ecommerce-container || true'
                    sh 'docker run -d --name ecommerce-container -p 8083:8080 ${DOCKER_IMAGE}'
                }
            }
        }
        stage ('Deploy to k8s') {
            steps{
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'ecom-k8s-app', contextName: '', 
                      credentialsId: 'k8s-token', namespace: 'webapps', serverUrl: 'https://6CBD3E0F81D90A2DC18D8820D3CC8A16.gr7.us-east-1.eks.amazonaws.com']]) 
                      {
                      sh "kubectl apply -f deployment-service.yaml -n webapps"
                      }
            }
        }
        stage ('Verify Deployment') {
            steps{
                 withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'ecom-k8s-app', contextName: '', 
                 credentialsId: 'k8s-token', namespace: 'webapps', serverUrl: 'https://6CBD3E0F81D90A2DC18D8820D3CC8A16.gr7.us-east-1.eks.amazonaws.com']]) 
                 {
                sh "kubectl get pods -n webapps"
                sh "kubectl get svc -n webapps"
                }
            }
        }

    }
    post {
        always {
            script {
                def jobName =env.JOB_NAME
                def buildNumber = env.BUILD_NUMBER
                def pipelineStatus = currentBuild.result ?: 'SUCCESS'
                def bannerColor = pipelineStatus.toUpperCase() == 'SUCCESS' ? 'green' : 'red'

                def body = """
                <html>
                <body>
                <div style="border: 4px solid ${bannerColor}; padding: 10px;">
                <h2>${jobName} - Build ${buildNumber}</h2>
                <div style="background-color: ${bannerColor}; padding: 10px;">
                <h3 style="color: white;">Pipeline Status: ${pipelineStatus.toUpperCase()}</h3>
                </div>
                <p>Check the <a href="${BUILD_URL}">console output</a>.</p>
                </div>
                </body>
                </html>
                """
                emailext (
                    subject: "${jobName} - Build ${buildNumber} - ${pipelineStatus.toUpperCase()}",
                    body: body,
                    to: 'learnandgrow459@gmail.com',
                    from: 'jenkins@example.com',
                    replyTo: 'jenkins@example.com',
                    mimeType: 'text/html',
                    attachmentsPattern: 'trivy-image-report.html, trivy-fs-report.html'
                )
                
            }
        }
    }
}