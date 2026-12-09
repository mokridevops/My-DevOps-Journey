
<img width="1841" height="943" alt="image" src="https://github.com/user-attachments/assets/cfc83d23-30c8-4794-bf56-7381a053e64f" />

<img width="1406" height="983" alt="image" src="https://github.com/user-attachments/assets/aee26a8a-20ed-431c-896c-d7cdc6bed1c7" />

<img width="858" height="841" alt="image" src="https://github.com/user-attachments/assets/339f5cf0-0968-43fc-8af1-d0321e02327a" />

<img width="734" height="701" alt="image" src="https://github.com/user-attachments/assets/0545e585-e84a-4f7e-b271-cc3b4cc68951" />

<img width="920" height="748" alt="image" src="https://github.com/user-attachments/assets/00de93b5-d23a-4dcc-83f5-f498d61d6698" />

pipeline {
    agent { 
        node { 
            label 'ROBOSHOP' 
        } 
    }
    environment {
        def appVersion = ""
        acc_id = "160885265516"
        project = "roboshop"
        component = "catalogue"
    }
    options {
        disableConcurrentBuilds()
        timeout(time: 15, unit: 'MINUTES')
    }
    /* parameters {
        string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
        text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')
        booleanParam(name: 'DEPLOY', defaultValue: true, description: 'Toggle this value')
        choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')
        password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
    } */
    // Build
    stages {
        stage('Read version'){
            steps{
                script {
                    def packageJson = readJSON file: 'package.json'
                    // Extract the version property
                    appVersion = packageJson.version
                    echo "The application version is: ${appVersion}"
                }
            }
        }
        stage('Install Dependencies') {
            steps {
                script {
                    sh """
                        npm install
                    """
                } 
            }
        }
        // this command gives us coverage report and test cases report, sonarqube access this to check quality gate
        stage('Unit tests') {
            steps {
                script {
                    sh """
                        npm test
                    """
                } 
            }
        }
        /* stage('SonarQube Analysis') {
            steps {
                // 'My SonarQube Server' must match the name configured in Jenkins System Settings
                withSonarQubeEnv('sonar-server') {
                    sh "${tool 'sonar-8'}/bin/sonar-scanner"
                }
            }
        }
        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    script {
                        def qg = waitForQualityGate() // Pauses pipeline
                        if (qg.status != 'OK') {
                            error "Pipeline aborted: ${qg.status}"
                        }
                    }
                }
            }
        } */
        stage('Check Dependabot Alerts') {
            steps {
                withCredentials([string(credentialsId: 'github-token', variable: 'GH_TOKEN')]) {
                    sh '''
                        set -e

                        REPO="daws-90s/catalogue"

                        curl -s -L \
                        -H "Accept: application/vnd.github+json" \
                        -H "Authorization: Bearer ${GH_TOKEN}" \
                        -H "X-GitHub-Api-Version: 2026-03-10" \
                        "https://api.github.com/repos/${REPO}/dependabot/alerts?state=open" \
                        -o alerts.json

                        echo "---- Open Dependabot Alerts ----"
                        jq -r '.[] | "\\(.number)\\t\\(.security_vulnerability.severity)\\t\\(.dependency.package.name)\\t\\(.security_advisory.ghsa_id)"' alerts.json

                        HIGH_CRITICAL_COUNT=$(jq '[.[] | select(.security_vulnerability.severity == "high" or .security_vulnerability.severity == "critical")] | length' alerts.json)

                        echo "High/Critical alert count: ${HIGH_CRITICAL_COUNT}"

                        if [ "$HIGH_CRITICAL_COUNT" -gt 0 ]; then
                            echo "❌ Found ${HIGH_CRITICAL_COUNT} High/Critical severity dependency alert(s). Failing build."
                            exit 1
                        else
                            echo "✅ No High/Critical dependency alerts found."
                        fi
                    '''
                }
            }
        }
        stage('Docker Build') {
            steps {
                script {
                    // in this block we get aws authentication
                    withAWS(credentials: 'aws-creds', region: 'us-east-1') {
                        sh """
                            aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${acc_id}.dkr.ecr.us-east-1.amazonaws.com
                            docker build -t ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion} .
                        """
                    }
                }
            }
        }
        stage('Trivy Scan') {
            steps {
                script {
                    def dockerfileScan = sh(
                        script: """
                            trivy config --exit-code 1 --severity HIGH,CRITICAL --format table ./Dockerfile
                        """,
                        returnStatus: true
                    )

                    def imageScan = sh(
                        script: """
                            trivy image --scanners vuln --pkg-types os --exit-code 1 --severity HIGH,CRITICAL --format table ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion}
                        """,
                        returnStatus: true
                    )

                    if (dockerfileScan != 0 || imageScan != 0) {
                        error "Trivy found HIGH/CRITICAL issues in Dockerfile and/or OS packages. Failing pipeline."
                    }
                }
            }
        }
        stage('ECR Image push') {
            steps {
                script {
                    // in this block we get aws authentication
                    withAWS(credentials: 'aws-creds', region: 'us-east-1') {
                        sh """
                            aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${acc_id}.dkr.ecr.us-east-1.amazonaws.com
                            docker push ${acc_id}.dkr.ecr.us-east-1.amazonaws.com/${project}/${component}:${appVersion}
                        """
                    }
                }
            }
        }
        stage('Deploy') {
            when {
                // Evaluates the boolean parameter directly
                expression { "${params.DEPLOY}" == "true" }
            }
            /* input {
                message "Should we continue?"
                ok "Yes, we should."
                submitter "alice,bob"
                parameters {
                    string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
                }
            } */
            steps {
                script {
                    sh """
                        echo "Deploying"
                    """
                }
            }
        }
    }

    post { 
        always { 
            echo 'I will always say Hello again!'
        }
        success { 
            echo 'I will run when success'
        }
        failure { 
            echo 'I will Run when it is failed'
        }
    }
}

--------------------

<img width="1045" height="772" alt="image" src="https://github.com/user-attachments/assets/122172b6-2449-4076-9cd8-9b0b18a33c03" />

{
  "name": "catalogue",
  "version": "1.5.0",
  "description": "product catalogue REST API",
  "main": "server.js",
  "scripts": {
    "test": "jest --testPathPattern=test/ --coverage --forceExit"
  },
  "jest": {
    "coverageDirectory": "coverage",
    "coverageReporters": ["lcov", "text", "clover"],
    "testResultsProcessor": "jest-junit"
  },
  "author": "SteveW",
  "license": "Apache-2.0",
  "devDependencies": {
    "jest": "^29.0.0",
    "jest-junit": "^16.0.0",
    "supertest": "^7.0.0"
  },
  "dependencies": {
    "body-parser": "^1.18.1",
    "express": "^4.15.4",
    "mongodb": "^4.7.0",
    "pino": "^5.10.8",
    "express-pino-logger": "^4.0.0",
    "pino-pretty": "^2.5.0",
    "@instana/collector": "^1.132.2",
    "redis": "^3.1.1"
  }
}

--------------
<img width="965" height="733" alt="image" src="https://github.com/user-attachments/assets/060236bb-467a-4a78-b6e4-96e87d174539" />


----
<img width="1126" height="703" alt="image" src="https://github.com/user-attachments/assets/827235db-93e5-430e-8ac9-a8e18a987a15" />

---------

<img width="1389" height="766" alt="image" src="https://github.com/user-attachments/assets/85c8468b-7339-48a3-80f4-c5ec7cd7b935" />

<img width="1227" height="739" alt="image" src="https://github.com/user-attachments/assets/531aba30-0990-480c-ae95-62faf1d5804a" />

<img width="1846" height="691" alt="image" src="https://github.com/user-attachments/assets/36adfb31-30bb-4855-a2de-f64a3a0c22ba" />

<img width="939" height="583" alt="image" src="https://github.com/user-attachments/assets/a51e8585-2f8b-4975-936f-d0066e88a41c" />

<img width="1072" height="748" alt="image" src="https://github.com/user-attachments/assets/f94e07e3-2174-4b9e-99b7-669f51a9123c" />


---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogue
  namespace: {{ .Values.namespace }}
  # labels related to deployment resource
  labels:
    project: roboshop
    tier: backend
    component: catalogue
spec:
  selector:
    matchLabels:
      project: roboshop
      tier: backend
      component: catalogue
  # Pod
  template:
    metadata:
      labels:
        project: roboshop
        tier: backend
        component: catalogue
    spec:
      containers:
      - name: catalogue
        image: "{{ .Values.deployment.imageRepo }}:{{ .Values.deployment.imageVersion }}"
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "100m"
            memory: "128Mi"
        envFrom:
        - configMapRef:
            name: catalogue

            


<img width="1001" height="850" alt="image" src="https://github.com/user-attachments/assets/c7568263-f94d-48bc-94dc-2e3b39f1c313" />

<img width="826" height="768" alt="image" src="https://github.com/user-attachments/assets/7a432dee-e36d-43b8-8706-77085eca1ef7" />

<img width="1129" height="762" alt="image" src="https://github.com/user-attachments/assets/f5cdc89b-600a-4667-b9cd-2dc541beefa1" />

<img width="1130" height="541" alt="image" src="https://github.com/user-attachments/assets/0e883861-9ab1-40a2-90e2-cc81a3b861d2" />


<img width="662" height="267" alt="image" src="https://github.com/user-attachments/assets/3dec3fe7-1f29-4e94-adfa-dd652e79e30c" />

<img width="706" height="292" alt="image" src="https://github.com/user-attachments/assets/18941c11-bf94-46fe-a261-5e57e5a5ffac" />


<img width="953" height="482" alt="image" src="https://github.com/user-attachments/assets/815b277d-169d-4d0f-b93b-7dd5c752e472" />

<img width="649" height="337" alt="image" src="https://github.com/user-attachments/assets/1e4ee41c-d54f-48fd-96a8-cfba2ab2324d" />

<img width="835" height="432" alt="image" src="https://github.com/user-attachments/assets/5dcfa122-0460-4a1c-8265-f3d161e8938e" />


Now, lets run the pipeline for SonarQube Analysis:

<img width="1787" height="964" alt="image" src="https://github.com/user-attachments/assets/0d2e9351-8f89-45b3-a915-404511e0f643" />

<img width="1872" height="897" alt="image" src="https://github.com/user-attachments/assets/f1473537-4ba7-48b6-94c5-772091dbc172" />
<img width="1888" height="905" alt="image" src="https://github.com/user-attachments/assets/0bbc3dba-60fa-4ceb-a6c7-05ca90224412" />

is analyzing the code and sending it to sonarqube server

<img width="1827" height="785" alt="image" src="https://github.com/user-attachments/assets/7e0afa75-fc7f-4f1d-9f9f-dbb583c711c7" />


<img width="1903" height="944" alt="image" src="https://github.com/user-attachments/assets/a8a3b15e-d756-45a7-bba8-05140655300c" />


<img width="1896" height="973" alt="image" src="https://github.com/user-attachments/assets/d5efed46-bfa8-4bb7-8dd6-75ba9934bc84" />

<img width="1895" height="885" alt="image" src="https://github.com/user-attachments/assets/9196d345-86a1-4f91-908f-88ae952679d4" />
<img width="1879" height="965" alt="image" src="https://github.com/user-attachments/assets/06e48e65-12f2-4dc0-b5e0-ad776427ab60" />
<img width="1891" height="936" alt="image" src="https://github.com/user-attachments/assets/96b5a709-2f88-400e-96e3-b35d21c03f72" />

if pipeline fails, developers will get a slack notification, and developers will check the notification and come and try to fix the sonarqube issues reported

<img width="1889" height="817" alt="image" src="https://github.com/user-attachments/assets/83d4697d-b881-4f33-b224-3571317d67ea" />

We got all these metrics, now we have to configure QUALITY GATES


<img width="1804" height="412" alt="image" src="https://github.com/user-attachments/assets/3f8ad40b-611f-4fb6-8264-d5998dd3b37f" />

<img width="612" height="225" alt="image" src="https://github.com/user-attachments/assets/b023078e-21e5-43b2-a906-25061c1f3108" />


<img width="1886" height="911" alt="image" src="https://github.com/user-attachments/assets/00fb6c3e-7a0a-4a8c-a2cf-1fd080e620ca" />


<img width="1897" height="932" alt="image" src="https://github.com/user-attachments/assets/1ffd9998-c344-4a38-a24d-eb09dea2788c" />


<img width="1887" height="937" alt="image" src="https://github.com/user-attachments/assets/84c30085-3b1b-4af4-b944-34e0da4eb75b" />

<img width="1840" height="776" alt="image" src="https://github.com/user-attachments/assets/9ad83bcc-7a55-4c91-8cbb-e8dcdfac62ac" />


<img width="1888" height="883" alt="image" src="https://github.com/user-attachments/assets/a92ce97b-bd5a-4141-a4a1-051aaa75cb11" />


<img width="1891" height="868" alt="image" src="https://github.com/user-attachments/assets/a1052f0f-c3b8-4905-abf1-017d0dda74e6" />


<img width="1894" height="891" alt="image" src="https://github.com/user-attachments/assets/c0c6bfe9-3037-4861-8f89-959208d5f793" />



<img width="1881" height="866" alt="image" src="https://github.com/user-attachments/assets/48db83cd-11af-4a52-a581-8f7b4b534d3c" />

We need to set this as Default


Now, lets run the pipeline again

<img width="1869" height="868" alt="image" src="https://github.com/user-attachments/assets/e2dcec50-8aea-45b6-a8cd-36c72cce9791" />

<img width="1889" height="875" alt="image" src="https://github.com/user-attachments/assets/371aa94a-d14d-4292-bc95-2901c47c40a9" />

<img width="1857" height="873" alt="image" src="https://github.com/user-attachments/assets/f91d3833-3330-46d6-8a57-07d21aafa1d2" />

<img width="1848" height="873" alt="image" src="https://github.com/user-attachments/assets/6aff9851-aa80-48c4-b6f9-27f5af6ffc35" />


<img width="1880" height="947" alt="image" src="https://github.com/user-attachments/assets/3084f603-161e-4371-b106-3f1c94ebfcc2" />

even though the sonarqube analysis shows the quality gates as failed, the pipeline shows as passed for SonarQubeAnalyis - why? because we created the quality gates, but we never checked it in our pipeline to fail the pipeline





















