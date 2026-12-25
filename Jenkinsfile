pipeline{
    agent { node{
            label 'jenkins-agent'
        }
    }
    stages{
        stage('Build'){
            steps{
                echo "building"
            }
        }
        stage('Test'){
            steps{
                script{

                echo "test"
                }
            }
        }
        stage('Deploy'){
            steps{
                echo "deployment of application"
            }
        }
    }

}