 // Stage 7: Deploy to Netlify
        stage('Deploy to Netlify') {
            steps {
                echo '🚀 Deploying to Netlify...'
                nodejs(nodeJSInstallationName: 'NodeJS') {
                    script {
                        // Install Netlify CLI if not present
                        sh 'npm install -g netlify-cli'
                        
                        // Deploy to Netlify using auth token
                        sh '''
                            echo "Starting Netlify deployment..."
                            netlify deploy --prod --dir=build --auth $NETLIFY_AUTH_TOKEN --site $NETLIFY_SITE_ID
                        '''
                    }
                }
                echo '✅ Deployment to Netlify completed!'
            }
        }
        