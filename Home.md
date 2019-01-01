1. Create free AWS account -> https://aws.amazon.com/free/activate-your-free-tier-account/

2. Create AWS developer account -> https://developer.amazon.com/

3. Install Node JS (https://nodejs.org/en/download/)

4. Install Ask Cli -> npm install -g ask-cli

5. Run the following command in shell terminal -> ask init (follow the set up steps that will allow ask to connect to alexa development console etc.)

6. Set up aws config -

 a) nano ~/.aws/credentials

       [default]

       aws_access_key_id= <your access key>

       aws_secret_access_key= <your secret access>


Workshop -

[Phase 1]

1. Create new Alexa skill -> ask new --skill-name call-me --lambda-name call-me

2. Open the generated project in IDE of your choice

3. Clone https://github.com/cs-sjha/call-me.git

4. Copy following files from cloned repo to generated project

 a. index.js with that under call-me/lambda/custom in generated project 

 b. skill.json with that under /call-me in the generated project

 c. en-US.json with that under call-me/models

5. Deploy the generated project -> ask deploy

6. Test via Alexa simulator (https://echosim.io/welcome)
