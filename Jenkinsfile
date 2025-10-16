pipeline {
	agent any

	environment {
		NODE_VERSION = '12'
		REMOTE_USER = 'ehruser'                      // your remote server username
		REMOTE_HOST = '10.20.100.56'                // your remote server IP or domain
		DEPLOY_PATH = '/var/www/html'                  // where your site lives on the server
	}

	tools {
		nodejs "${NODE_VERSION}"
	}

	stages {
		stage('Install Dependencies') {
			steps {
				sh 'node -v'
				sh 'npm install'
			}
		}

		stage('Build') {
			steps {
				sh 'npm run build'
			}
		}

		stage('Archive Build Contents') {
			steps {
				dir('build') {
					archiveArtifacts artifacts: '**', fingerprint: true
				}
			}
		}

		stage('Deploy to Remote Server') {
			steps {
				// Using Jenkins SSH credentials (add an SSH Username with Private Key type)
				sshagent (credentials: ['testdoc-ssh-key']) {
					sh """
						echo "Connecting to ${REMOTE_HOST}..."

						# Clear old files
						ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${REMOTE_HOST} 'sudo rm -rf ${DEPLOY_PATH}/*'

						# Copy new build to a temp directory
						scp -r build/* ${REMOTE_USER}@${REMOTE_HOST}:/tmp/deploy-temp

						# Move to final location and restart nginx
						ssh ${REMOTE_USER}@${REMOTE_HOST} '
							sudo mv /tmp/deploy-temp/* ${DEPLOY_PATH}/ &&
							sudo rm -rf /tmp/deploy-temp &&
							sudo systemctl restart nginx
						'
					"""
				}
			}
		}
	}
}
