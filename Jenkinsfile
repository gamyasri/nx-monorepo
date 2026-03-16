pipeline {
    agent any

    tools {
        nodejs 'NodeJS-18'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }
        stage('Build Angular App') {
            steps {
                // Replace 'nx-monorepo' with your app name in nx.json
                bat 'npx nx build nx-monorepo --prod'
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'dist/apps/nx-monorepo/**', fingerprint: true
            }
        }
    }
}
