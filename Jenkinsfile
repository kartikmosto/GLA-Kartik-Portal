pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code downloaded successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'test -s index.html'
                echo 'Student Portal Build Successful'
            }
        }

        stage('Test') {
            steps {
                sh 'grep -q "GLA University" index.html'
                sh 'grep -q "Student Portal" index.html'
                sh 'grep -q "Kartik Jindal" index.html'
                echo 'All Tests Passed Successfully'
            }
        }
    }
}
