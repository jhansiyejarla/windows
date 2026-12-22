pipeline {
    agent 
    {
        label 'agent-shared-5'
    }
    environment {
        APP_NAME = 'sre-lab'
        greetings = 'Building.. ${env.JOB_NAME}'
    }
    parameters{
        string (name:'TARGET',defaultValue:'dev',description:'Environment Value')
        choice (name:'LEVEL',choices : ['quick','full',],description : 'How much to run')
        booleanParam (name : 'Fail_on_purpose',defaultValue:false,description:'Fail the  build')
    }
    stages {
        stage('terraform'){
            steps{
                sh '''
                    cd ec2-tools
                    aws sts get-caller-identity
                    terraform init
                    terraform plan
                '''
            }
        }
        stage('Always run'){
            steps{
                echo "Target is ${params.TARGET}, level is ${params.LEVEL}"
            }
        }
        stage('when full') {
            when { expression { params.LEVEL == 'full'}}
                steps {
                    echo "Running the full set"
                }
        }
        stage('Host') {
            steps {
                script {
                    sh 'hostname'
                }
            }
        }
        stage("versions") {
            steps {
                script {
                    sh '''
                        git --version
                        docker --version
                        terraform --version
                        python3 --version
                    '''
                }
            }
        }
        stage("environment") {
            APP_NAME = 'sre-lab'
            greetings = 'Building.. ${env.JOB_NAME}'
            AWS_DEFAULT_REGION = 'ap-south-2'
            AWS_ACCESS_KEY_ID = credentials('aws-access-key-id')
            AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')
                
            steps {
                script {
                    echo "${greetings}, build number ${env.BUILD_NUMBER}"
                }
            }
        }
    }
}
