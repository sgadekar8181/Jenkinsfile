pipeline {
    agent any
    
    triggers {
        githubPush()
    }
    
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
        
        stage('Welcome') { // Renamed to keep stage names unique
            steps {
                echo 'Hello from Sachin...'
            }
        }
    }
}
