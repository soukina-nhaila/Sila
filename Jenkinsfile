pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Prepare Reports') {
            steps {
                sh '''
                    mkdir -p reports/zap
                    chmod 777 reports/zap
                '''
            }
        }

        stage('OWASP ZAP Baseline Scan') {
            steps {
                script {
                    def scanStatus = sh(
                        returnStatus: true,
                        script: '''
                            WORKSPACE_REL="${WORKSPACE#/var/jenkins_home/}"

                            docker run --rm \
                              -v jenkins_home:/zap/wrk \
                              zaproxy/zap-stable \
                              zap-baseline.py \
                              -t http://host.docker.internal:3000 \
                              -m 3 \
                              -I \
                              -r "${WORKSPACE_REL}/reports/zap/zap-baseline.html" \
                              -J "${WORKSPACE_REL}/reports/zap/zap-baseline.json"
                        '''
                    )

                    echo "ZAP scan exit code: ${scanStatus}"

                    if (scanStatus != 0) {
                        unstable('ZAP reported warnings or scan issues. Check the reports.')
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/zap/*', allowEmptyArchive: true
        }
    }
}
