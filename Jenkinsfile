pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Run script') {
      steps {
        // ensure script has LF endings, make executable and run
        sh '''
          if [ -f bluewave_start.sh ]; then
            sed -i 's/\r$//' bluewave_start.sh || true
            chmod +x bluewave_start.sh || true
            ./bluewave_start.sh
          else
            echo "bluewave_start.sh not found!"
            exit 1
          fi
        '''
      }
    }
  }
  post {
    always {
      archiveArtifacts artifacts: 'bluewave_start.sh', onlyIfSuccessful: false
    }
  }
}
