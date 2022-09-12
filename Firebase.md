# Introduction
Firebase is a multifaceted tool developed by google. It allows for management and hosting of different types of project (webhosting, database, etc.). I am using it to host my portfolio since angular offers deployment integration for the portfolio.

Firebase also offers builtin SSL (HTTPS) connections and DDNS.

I did following steps to setup firebase for deployment.

# Create firebase account
Log into firebase and create an empty project using the add project wizard.

# Install Process
I followed the instructions provided by firebase: https://firebase.google.com/docs/cli#install-cli-mac-linux

1. Install via npm: `npm install -g firebase-tools`
2. Login to firebase: `firebase login`
3. If you are using SSH and do not have access to a web browser: `firebase login --no-localhost`

# Setup on deployment machine
After installing firebase, it needs to be configured to host.

1. Create a folder for the project and navigate inside it: `mkdir firebase && cd firebase` 
2. Initialize project: `firebase init`
3. Select the following options in the prompts you are given: `Use an existing project`, `default public directory`, `Configure as a single-page app? Yes`, `Set up automatic builds and deploys with Github? No`
4. Start the server: `firebase deploy --only hosting`

# Setup on development machine
In order to push updates to local hardware, you need to install angular's firebase deployment package

1. Install firebase on development machine
2. Add angular dependencies: `ng add @angular/fire` 
3. Fill the prompts accordingly 
4. deploy changes using `ng deploy`

# Configure to use my domain name
I was able to follow [these instructions](https://firebase.google.com/docs/hosting/custom-domain) to redirect my firebase app to my domain name. SSL is built in.