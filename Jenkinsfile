pipeline{
    agent any

    stages{
        steps{
        stage ('Checkout SCM'){
    checkout scm
    echo "Code checked out successfully"

    }
        }
stage ('Install Tools'){
    steps{
    sh "sudo apt update"
    sh "sudo apt install nodejs npm nginx-y"
    echo "Nodejs and npm installed successfully"
    }
}
    stage ('Install Dependencies'){
        steps{
    sh "npm install"
    echo "Dependencies installed successfully"
    }
    }
    stage ('Build'){
        steps{
    sh "npm run build"
    echo "Build completed successfully"
    }
    }
    stage ('Deploy'){
        steps{
    sh"cd React-Jenkins-app/"        
    sh "sudo cp -r dist/* /var/www/html/"
    sh "sudo systemctl restart nginx"
    echo "Application deployed successfully"
    }
    }
}
}