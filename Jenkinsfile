pipeline {

    agent any

    tools {

        jdk 'JDK_21'
        maven 'MAVEN'

    }

    environment {
        
        SCANNER_HOME = tool 'sonar-scanner'
        DOCKER_IMAGE = "syedsohail321/ecommerce_app_2"
        GIT_REPO_NAME = "jenkins_project_3"
        GIT_USER_NAME = "SyedSohail123"
        IMAGE_TAG = "build-${BUILD_NUMBER}"
    
    }

    stages {

        stage ('Git Checkout') {
            steps {
                git url: 'https://github.com/SyedSohail123/jenkins_project_3.git' , branch: 'main'
            }
        }

        stage ('Compiling the Java code') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage ('Running Unit Tests') {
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
                withSonarQubeEnv('Sonar') {
                    sh '''
                    ${SCANNER_HOME}/bin/sonar-scanner \
                    -Dsonar.projectName=ECommerce \
                    -Dsonar.projectKey=ECommerce \
                    -Dsonar.java.binaries=target/classes
                    '''
                }
            }
        }

        // stage('Quality Gate') {
        //     steps {
        //         timeout(time: 5, unit: 'MINUTES') {
        //             waitForQualityGate abortPipeline: true
        //         }
        //     }
        // }

        stage ('Building the Application Code') {
            steps {
                sh 'mvn package -DskipTests=true'
            }
        }

        stage ('Pushing the Artifact to Nexus') {
            steps {
                withMaven(globalMavenSettingsConfig: 'maven-setting', jdk: 'JDK_21', maven: 'MAVEN') {
                    sh 'mvn deploy -DskipTests=true'
                }
            }
        }

        stage ('Building and Tagging Docker Image') {
            steps {
                withDockerRegistry(credentialsId: 'docker-cred', url: '') {
                    sh 'docker image build -t "${DOCKER_IMAGE}:${IMAGE_TAG}" .'
                }
            }
        }

        stage ('Scanning the Docker Image') {
            steps {
                sh 'trivy image --format table -o trivy-image-report.html "${DOCKER_IMAGE}:${IMAGE_TAG}"'
                archiveArtifacts artifacts: 'trivy-image-report.html, trivy-fs-report.html', fingerprint: true
            }
        }

        stage ('Pushing the Image to DockerHub') {
            steps {
                withDockerRegistry(credentialsId: 'docker-cred', url: '') {
                    sh 'docker push "${DOCKER_IMAGE}:${IMAGE_TAG}"'
                }
            }
        }

        stage ('Updating the Deployment File') {
            steps {
                script {
                    withCredentials([string(credentialsId: 'github-cred', variable: 'GITHUB_TOKEN')]) {
                        sh '''
                        set -e
                        git config user.name "Syed Sohail"
                        git config user.email "sohaildevops.1992@gmail.com"

                        git fetch origin
                        git checkout main
                        git reset --hard origin/main

                        sed -i "s|image:.*|image: ${DOCKER_IMAGE}:${IMAGE_TAG}|" deployment-service.yaml
                        git add deployment-service.yaml 
                        git diff --cached --quiet || git commit -m "Updated image to ${IMAGE_TAG}"
                        git push "https://x-access-token:${GITHUB_TOKEN}@github.com/${GIT_USER_NAME}/${GIT_REPO_NAME}.git" HEAD:main
                        '''
                    }
               }
            }
        }

        stage ('Deploying the Application to Container') {
            steps {
                script {
                    sh '''
                    docker stop ecommerce-cont || true && docker rm ecommerce-cont || true
                    docker run -d --name ecommerce-cont -p 8083:8080 "${DOCKER_IMAGE}:${IMAGE_TAG}"
                    '''
                }
            }
        }

        stage ('Deploy to Kubernetes') {
            steps {
                withKubeConfig(caCertificate: '', clusterName: 'kastro-eks', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', restrictKubeConfigAccess: false, serverUrl: 'https://906738AA73564060F071C9275B2A2059.gr7.us-east-1.eks.amazonaws.com') {
                    sh "kubectl apply -f deployment-service.yaml -n webapps"
                }
            }
        }

        stage ('Verify the Deployment') {
            steps {
                withKubeConfig(caCertificate: '', clusterName: 'kastro-eks', contextName: '', credentialsId: 'k8-token', namespace: 'webapps', restrictKubeConfigAccess: false, serverUrl: 'https://906738AA73564060F071C9275B2A2059.gr7.us-east-1.eks.amazonaws.com') {
                    sh "kubectl get pods -n webapps"
                    sh "kubectl get svc -n webapps"
                }
            }
        }
    }

    post {
        always {
            script {
                def jobName = env.JOB_NAME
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

                emailext(
                    subject: "${jobName} - ${buildNumber} - ${pipelineStatus.toUpperCase()}",
                    body: body,
                    to: 'sohailnitw9@gmail.com',
                    from: 'sohailnitw9@gmail.com',
                    replyTo: 'sohailnitw9@gmail.com',
                    mimeType: 'text/html',
                    attachmentsPattern: 'trivy-image-report.html, trivy-fs-report.html'
                    // subject: "Jenkins Test - Build ${BUILD_NUMBER}",
                    // body: "This is a test email from Jenkins. Build URL: ${BUILD_URL}",
                    // to: 'sohailnitw9@gmail.com'
                )
            }
        }
    }
}