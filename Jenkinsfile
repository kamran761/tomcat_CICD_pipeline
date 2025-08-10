pipeline{
    
    agent any
    
    tools{
        maven 'mymaven'
    }
    
    stages{
        stage('checkout code')
        {
            steps{
                git  'https://github.com/kamran761/tomcat_CICD_pipeline.git'
            }
        }
        
        stage('Build and Deploy the Code')
        {
            steps{
                sh 'mvn clean install package'
            }
            
            post{

                 success{
                    deploy adapters: [tomcat9(credentialsId: 'tomcat1', path: '', url: 'http://localhost:9090/')], contextPath: null, war: '**/*.war'
                }
                
            }
        }
        
    }
    }
    
