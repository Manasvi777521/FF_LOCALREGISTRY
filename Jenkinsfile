pipeline{
  agent any
  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="student-demo-app"
  }
  stages{
    stage('1.checout code'){
      steps{
        checkout scm
      }
    }
    stage('2.application build and test'){
      steps{
        echo "Verifying python syntax..."
        bat '"C:\\Users\\manasvi\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m py_compile app.py'
      }
    }
    stage('3.docker builf and tagged'){
      steps{
        echo "building image tagged with build..."
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
      }
    }
    stage('4.push image'){
      steps{
        echo "pushing image to local registry"
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
      }
    }
  }
  post{
    success{
      echo "PIPELINE SUCCESSFULL ! Image  ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} added to local registry"
    }
  }
}
