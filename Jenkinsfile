pipeline {
    agent any
	environment {
    		MAVEN_OPTS = '-Xms128m -Xmx512m'
		AWS_REGION = 'ap-south-1'
        ECR_REGISTRY = '417873488781.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_REPOSITORY = 'java-addressbook'
		K8S_HOST = '172.31.12.171'
    	}

    stages {
        stage('Build and Test') {
            steps {
                sh 'mvn clean test'
            }
        }

        stage('SonarCloud Analysis') {
            steps {
                withSonarQubeEnv('SonarCloud') {
                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                        -Dsonar.projectKey=ramyash25_java-addressbook \
                        -Dsonar.organization=ramyash25 \
			-Dsonar.projectName="Java Address Book"
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    script {
                        def qg = waitForQualityGate()
                        if (qg.status != 'OK') {
                            error "Quality Gate failed: ${qg.status}"
                        }
                    }
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }
	stage('Docker Build') {
    		steps {
        	sh '''
            	pwd
            	ls -lh
            	ls -lh target/addressbook.war
            	cat Dockerfile
            	docker build -t addressbook:${BUILD_NUMBER} .
        	'''
    		}
	}
 	stage('Trivy Security Scan') {
    		steps {
        	sh 'trivy image --severity HIGH,CRITICAL --exit-code 1 addressbook:${BUILD_NUMBER}'
    		}
	}
	stage('Push to AWS ECR') {
            steps {
            sh '''
            /usr/local/bin/aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}

            docker tag addressbook:${BUILD_NUMBER} ${ECR_REGISTRY}/${ECR_REPOSITORY}:${BUILD_NUMBER}

            docker push ${ECR_REGISTRY}/${ECR_REPOSITORY}:${BUILD_NUMBER}
            '''
            }
	}
    
  
stage('Deploy to Kubernetes') {
    steps {
        withCredentials([
            sshUserPrivateKey(
                credentialsId: 'k8s-ec2-ssh',
                keyFileVariable: 'SSH_KEY',
                usernameVariable: 'SSH_USER'
            )
        ]) {
            sh '''
                set -e
                set +x

                echo "Preparing Kubernetes manifests..."

                mkdir -p k8s-rendered

                sed "s|IMAGE_PLACEHOLDER|${ECR_REGISTRY}/${ECR_REPOSITORY}:${BUILD_NUMBER}|" \
                    k8s/deployment.yaml > k8s-rendered/deployment.yaml

                cp k8s/service.yaml k8s-rendered/service.yaml

                echo "Copying manifests to Kubernetes EC2..."

                ssh -i "$SSH_KEY" \
                    -o BatchMode=yes \
                    -o StrictHostKeyChecking=accept-new \
                    "$SSH_USER@${K8S_HOST}" \
                    "mkdir -p /tmp/addressbook-k8s"

                scp -i "$SSH_KEY" \
                    -o BatchMode=yes \
                    -o StrictHostKeyChecking=accept-new \
                    k8s-rendered/deployment.yaml \
                    k8s-rendered/service.yaml \
                    "$SSH_USER@${K8S_HOST}:/tmp/addressbook-k8s/"

                ssh -i "$SSH_KEY" \
                    -o BatchMode=yes \
                    -o StrictHostKeyChecking=accept-new \
                    "$SSH_USER@${K8S_HOST}" \
                    "AWS_REGION='${AWS_REGION}' ECR_REGISTRY='${ECR_REGISTRY}' bash -s" <<'REMOTE'

set -euo pipefail

echo "Refreshing ECR authentication..."

TOKEN=$(aws ecr get-login-password --region "$AWS_REGION")

kubectl create secret docker-registry ecr-secret \
    --docker-server="$ECR_REGISTRY" \
    --docker-username=AWS \
    --docker-password="$TOKEN" \
    --dry-run=client -o yaml | kubectl apply -f -

unset TOKEN

echo "Applying Kubernetes Service..."

kubectl apply -f /tmp/addressbook-k8s/service.yaml

echo "Applying Kubernetes Deployment..."

kubectl apply -f /tmp/addressbook-k8s/deployment.yaml

echo "Waiting for rollout..."

kubectl rollout status deployment/addressbook-deployment \
    --timeout=180s

echo "Checking application pods..."

kubectl get pods -l app=addressbook -o wide

echo "Checking Kubernetes service..."

kubectl get service addressbook-service

REMOTE
            '''
        }
    }
}
	
     
    }
}

