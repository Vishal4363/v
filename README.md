"# Devops git practice" 
"This is a new line" 


Create index.html file

create repo in git

Run the following commands:
git init
git add .
git commit -m "Portfolio website first commit"
git branch -M main
git remote add origin https://github.com/your-username/portfolio-jenkins.git
git push -u origin main

configure jenkins

Configure github webhook

create new item in jenkins (pipeline)

Pipeline Script:
pipeline {
    agent any
    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/your-username/portfolio-jenkins.git'            ??change the link
            }
        }
        stage('Deploy Website') {
            steps {
                script {
                    def deployPath = "C:\\jenkins-deploy\\portfolio\\"
                    bat "xcopy * ${deployPath} /E /Y"
                }
            }
        }
    }
    post {
        success {
            echo "Deployment Successful!"
        }
    }
}
