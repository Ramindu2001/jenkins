pipeline {
  agent any

  tools {
    maven "M3"
  }

  environment {
    MVN_OPTS = "-B -DskipTests=false"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout([$class: 'GitSCM',
          branches: [[name: '*/main']],
          userRemoteConfigs: [[url: 'https://github.com/<your-user>/<your-repo>.git']]])
      }
    }

    stage('Build') {
      steps {
        sh "mvn ${MVN_OPTS} clean package"
      }
      post { success { echo "Build succeeded" } failure { echo "Build failed" } }
    }

    stage('Test') {
      steps {
        sh "mvn -B test"
      }
      post { always { junit '**/target/surefire-reports/*.xml' } }
    }

    stage('Archive') {
      steps {
        archiveArtifacts artifacts: 'target/*.war', fingerprint: true
      }
    }
  }

  post {
    success { echo "Pipeline finished successfully." }
    failure { echo "Pipeline failed." }
    always { cleanWs() }
  }
}
