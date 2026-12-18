// Complete CI/CD workflow (9 stages) across 3 agents:
// 1. Git Checkout            -> maven_jenkins_1
// 2. Clean                   -> maven_jenkins_1
// 3. Compile                 -> maven_jenkins_1
// 4. Test                    -> maven_jenkins_1
// 5. Package                 -> maven_jenkins_1
// 6. Archive                 -> maven_jenkins_1
// 7. Push to Nexus           -> maven_jenkins_2_changed
// 8. Approve Production Deploy -> agent none (sends email & waits for approval)
// 9. Deploy to Tomcat        -> maven_jenkins_3

pipeline {

    // Top-level agent is none; each stage selects its own agent
    agent none

    triggers {
        githubPush()
    }

    environment {
        APP_NAME = 'maven-web-application'
        VERSION = '1.0'

        MAVEN_HOME = '/opt/apache-maven-3.9.16'
        PATH = "${MAVEN_HOME}/bin:${env.PATH}"

        NEXUS_URL = 'http://13.51.160.81:8081'
        NEXUS_RELEASES_REPO = 'NanaRelease'
        NEXUS_SNAPSHOTS_REPO = 'NanaSnapshot'

        TOMCAT_HOST = '16.171.129.12'
        TOMCAT_USER = 'tomcat'
        TOMCAT_WEBAPPS_DIR = '/opt/apache-tomcat-9.0.124/webapps'

        APPROVER_EMAIL = 'dankwisa.gh@gmail.com'
    }

    stages {

        // STAGE 1: GitHub Checkout (on Maven_server_Agent_1)
        stage('Git Checkout') {
            agent {
                label 'Maven_server_Agent_1'
            }
            steps {
                echo 'Downloading source code from GitHub'
                git branch: 'main',
                    url: 'https://github.com/isaacsnipe/MavenProject.git'
            }
        }

        // STAGE 2: Maven Clean (on Maven_server_Agent_1)
        stage('Clean') {
            agent {
                label 'Maven_server_Agent_1'
            }
            steps {
                echo 'Cleaning previous Maven builds'
                sh 'mvn clean'
            }
        }

        // STAGE 3: Compile Java Source Code (on Maven_server_Agent_1)
        stage('Compile') {
            agent {
                label 'Maven_server_Agent_1'
            }
            steps {
                echo 'Compiling Java source code'
                sh 'mvn compile'
            }
        }

        // STAGE 4: Run Unit Tests (on Maven_server_Agent_1)
        stage('Test') {
            agent {
                label 'Maven_server_Agent_1'
            }
            steps {
                echo 'Running unit tests'
                sh 'mvn test'
            }
        }

        // STAGE 5: Package Application (on Maven_server_Agent_1)
        stage('Package') {
            agent {
                label 'Maven_server_Agent_1'
            }
            steps {
                echo 'Packaging application into WAR file'
                sh 'mvn package'
            }
        }

        // STAGE 6: Archive WAR Artifact & Stash for Other Agents (on Maven_server_Agent_1)
        stage('Archive') {
            agent {
                label 'Maven_server_Agent_1'
            }
            steps {
                echo 'Archiving generated WAR file'
                archiveArtifacts artifacts: 'target/*.war',
                                 fingerprint: true

                // Stash pom.xml and built target/ so Jenkins_Worker1 and Jenkins_Worker2 can access them
                stash name: 'build-output',
                      includes: 'pom.xml, target/**'
            }
        }

        // STAGE 7: Push WAR Artifact to Nexus (on Maven_server_Agent_1)
        stage('Push to Nexus') {
            agent {
                label 'Maven_server_Agent_1'
            }
            steps {
                echo 'Publishing WAR artifact to Nexus Repository'
                unstash 'build-output'

                withCredentials([usernamePassword(
                    credentialsId: 'Nexus_creds',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        SETTINGS_FILE="/tmp/nexus-settings-${BUILD_TAG}.xml"
                        trap 'rm -f "$SETTINGS_FILE"' EXIT

                        cat << EOF > "$SETTINGS_FILE"
<settings>
  <servers>
    <server>
      <id>nexus</id>
      <username>${NEXUS_USER}</username>
      <password>${NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
EOF
                        mvn -s "$SETTINGS_FILE" deploy -DskipTests
                    '''
                }
            }
        }

        // STAGE 8: Notify Manager & Await Approval (no agent held while waiting)
        stage('Approve Production Deploy') {
            agent none
            steps {
                echo "Sending approval request email to ${APPROVER_EMAIL}"

                mail(
                    to: "${APPROVER_EMAIL}",
                    subject: "Approval Required: Deploy ${APP_NAME} v${VERSION} (Build #${BUILD_NUMBER})",
                    body: """Hello,

Build #${BUILD_NUMBER} of ${APP_NAME} (v${VERSION}) has passed testing, archived, and been pushed to Nexus.
It is now awaiting your approval to deploy to Tomcat (${TOMCAT_HOST}).

Approve or Decline here:
${BUILD_URL}input

Full Build Console:
${BUILD_URL}console
"""
                )

                timeout(time: 24, unit: 'HOURS') {
                    input(
                        message: "Approve deploying ${APP_NAME} (v${VERSION}) to Tomcat (${TOMCAT_HOST})?",
                        ok: 'Approve & Deploy',
                        submitterParameter: 'APPROVED_BY'
                    )
                }

                echo "Deployment approved by: ${env.APPROVED_BY ?: 'authorized user'}"
            }
        }

        // STAGE 9: Deploy to Tomcat (on Maven_server_Agent_1)
        stage('Deploy to Tomcat') {
            agent {
                label 'Maven_server_Agent_1'
            }
            steps {
                echo 'Deploying WAR file to Apache Tomcat'
                unstash 'build-output'

                sshagent(credentials: ['tomcat-deploy-ssh']) {
                    sh '''
                        WAR_FILE=$(find target -maxdepth 1 \
                            -type f -name "*.war" -print -quit)

                        if [ -z "$WAR_FILE" ]; then
                            echo "ERROR: WAR file not found"
                            exit 1
                        fi

                        echo "Deploying $WAR_FILE to Tomcat"

                        scp "$WAR_FILE" \
                            "$TOMCAT_USER@$TOMCAT_HOST:$TOMCAT_WEBAPPS_DIR/"
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
        success {
            echo 'SUCCESS: Application built and deployed to Tomcat!'
        }
        failure {
            echo 'FAILURE: Pipeline execution failed!'
        }
    }
}
