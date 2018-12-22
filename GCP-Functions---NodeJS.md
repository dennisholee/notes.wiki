# Environment setup
1. Install google functions emulator
`npm install --save-dev @google-cloud/functions-emulator`

2. Set the GCP project ID
`npx functions config set projectId {GCP Project ID}`

# Sample Functions Deployment on Emulator
1. Clone src from repository
`git clone https://github.com/dennisholee/my-gcp-function.git ~/`

2. Deploy function
`npx functions deploy greet --trigger-http`

3. Test function
`npx functions call greet --data '{"message" , "dennis"}'`