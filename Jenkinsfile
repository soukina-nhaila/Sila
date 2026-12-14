
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    stages {

        stage('1 - Checkout') {
            steps {
                checkout scm

                sh '''
                    echo "Branch:"
                    git branch --show-current
                    echo "Project directory:"
                    pwd
                '''
            }
        }

        stage('2 - Build Docker Images') {
            steps {
                sh '''
                    set -eu

                    echo "Building SILA Backend..."
                    docker build \
                        -t sila-backend:latest \
                        ./backend

                    echo "Building SILA Frontend..."
                    docker build \
                        --build-arg NEXT_PUBLIC_API_URL=http://localhost:8000 \
                        -t sila-frontend:latest \
                        ./frontend

                    echo "Pulling MongoDB image..."
                    docker pull mongo:7

                    echo "Images prepared successfully."
                    docker images
                '''
            }
        }

        stage('3 - Trivy Vulnerability Scans') {
            steps {
                sh '''
                    set -eu

                    mkdir -p reports/trivy

                    docker volume create trivy-cache

                    docker pull aquasec/trivy:0.77.0

                    docker rm -f trivy-scan 2>/dev/null || true

                    docker run -d \
                        --name trivy-scan \
                        -v trivy-cache:/root/.cache/trivy \
                        --entrypoint /bin/sh \
                        aquasec/trivy:0.77.0 \
                        -c "sleep 3600"

                    docker exec trivy-scan mkdir -p /tmp/reports

                    scan_image() {
                        IMAGE_NAME="$1"
                        IMAGE_FILE="$2"

                        echo "======================================"
                        echo "Scanning image: $IMAGE_NAME"
                        echo "======================================"

                        docker save \
                            -o "$WORKSPACE/${IMAGE_FILE}.tar" \
                            "$IMAGE_NAME"

                        docker cp \
                            "$WORKSPACE/${IMAGE_FILE}.tar" \
                            "trivy-scan:/tmp/${IMAGE_FILE}.tar"

                        docker exec trivy-scan \
                            trivy --timeout 15m image \
                            --input "/tmp/${IMAGE_FILE}.tar" \
                            --scanners vuln \
                            --severity HIGH,CRITICAL \
                            --format json \
                            --output "/tmp/reports/${IMAGE_FILE}.json"

                        docker cp \
                            "trivy-scan:/tmp/reports/${IMAGE_FILE}.json" \
                            "$WORKSPACE/reports/trivy/${IMAGE_FILE}.json"

                        rm -f "$WORKSPACE/${IMAGE_FILE}.tar"

                        echo "Scan completed: $IMAGE_NAME"
                    }

                    scan_image "sila-backend:latest" "backend"
                    scan_image "sila-frontend:latest" "frontend"
                    scan_image "mongo:7" "mongodb"
                '''
            }
        }

        stage('4 - Kubernetes Misconfiguration Scan') {
            steps {
                sh '''
                    set -eu

                    echo "Scanning Kubernetes manifest..."

                    docker exec trivy-scan \
                        mkdir -p /project/devops/kubernetes

                    docker cp \
                        "$WORKSPACE/devops/kubernetes/sila.yaml" \
                        trivy-scan:/project/devops/kubernetes/sila.yaml

                    docker exec trivy-scan \
                        trivy --timeout 15m fs \
                        --scanners misconfig \
                        --severity HIGH,CRITICAL \
                        --format json \
                        --output /tmp/reports/kubernetes-misconfig.json \
                        /project/devops/kubernetes/sila.yaml

                    docker cp \
                        trivy-scan:/tmp/reports/kubernetes-misconfig.json \
                        "$WORKSPACE/reports/trivy/kubernetes-misconfig.json"

                    echo "Kubernetes scan completed."
                '''
            }
        }

        stage('5 - Security Reports') {
            steps {
                sh '''
                    echo "Generated Trivy reports:"
                    ls -lh reports/trivy/

                    echo "Security scans completed."
                    echo "HIGH and CRITICAL findings are documented."
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'reports/trivy/*.json',
                allowEmptyArchive: true,
                fingerprint: true
            )

            sh '''
                docker rm -f trivy-scan 2>/dev/null || true
            '''
        }

        success {
            echo 'SILA DevSecOps Workshop 5 pipeline completed.'
        }

        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
