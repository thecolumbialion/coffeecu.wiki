# Coffee@CU Wiki

# Documentation:
## Access the server:
We run this site on a Digital Ocean maintained by the ADI team. 
For those authorized to work on the site, you need to generate a key to authenticate your device before accessing the site.
To generate this key, go to Terminal and type:
`ssh-keygen -t rsa -b 4096`
`ssh-keygen -t rsa`

Do not enter a passphrase or password — just click enter until the key is generated. This command will print out a fingerprint from your key. Since we need the full key, use vim or nano on the file path the key is saved in. Note: a fingerprint will look something like this:
`SHA256:AnrDG1bkV9u4HZ6CVw4Qvo8EXkhPpyzxf+Bhn+GZnLU`

You will need the file path to the public key for deploying the app, so be sure to save it. 
Once you have gotten the actual key, log into the Digital ocean account. Click the profile photo image, go to settings, then security, and an account for your name. In the box that pops up, paste your full key. If done correctly, you will now be able to ssh into the droplet from your computer by typing:
ssh root@coffeecu.com (if that fails, you can also try ssh root@162.243.165.50 or whatever the IP address you are working with is)

For trouble shooting, you can visit https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-freebsd-server for more tips and instructions.


***


## Deployment:

### Steps to deploy: 
0. If you haven’t deployed previously, install MUP 
`$ npm install -g mup`
1. FIRST STEP: `ssh` into coffee@CU:
`$ ssh root@coffeecu.com`
2. Save images 
   * This is the file path to the photos library: `/opt/coffeecu/current/bundle/upload`
   * Copies all current user photos to another directory: 
`$ cp /opt/coffeecu/current/bundle/upload/* /opt/coffeecu-photos`
3. Need two files in `.deploy/` folder: 
   * **`MUP.js`** will be uploaded to github when it is updated
   * **`settings.js`** is same as our local version 
4. `cd` into coffee@cu 
5. Run setup command: 
`$ mup setup`
6. Run deploy command: 
`$ mup deploy` 
7. LAST STEP: Move photos Back. 
When photos get deleted after running map deploy, move them back with this command: 
`$ cp /opt/coffeecu-photos/* /opt/coffeecu/current/bundle/upload`

## What is Meteor Up (MUP)?
To simplify the deployment process we use Meteor Up, a great tool that allows you to deploy a Meteor app to a server. 

To use it, follow the instructions on the Github (https://github.com/zodern/meteor-up) page exactly. If you run into an error during the process, you most likely did not follow the instructions exactly. Make sure to try again 

You mup.js file should look like this:
```
> module.exports = {
>   servers: {
>     one: {
>       // TODO: set host address, username, and authentication method
>       host: ‘{INSERT DROPLET IP ADDRESS HERE}’,
>       username: 'root',
> //this path may be different for you if you saved key in a different location
>        pem: '~/.ssh/id_rsa' 
>     }
>   },

>   meteor: {
>     // TODO: change app name and path
>     name: 'coffeecu',
>     path: ‘{path to coffeecu files on your local computer}’,

>     servers: {
>       one: {},
>     },

>     buildOptions: {
>       serverOnly: true,
>     },

>     env: {
>       // If you are using ssl, it needs to start with https://
>       ROOT_URL: 'http://coffeecu.com',
>       MONGO_URL: 'mongodb://localhost/meteor',
> //mailgun url      
> MAIL_URL: ‘MAIL URL’,
>     },

>     // ssl: { // (optional)
>     //   // Enables let's encrypt (optional)
>     //   autogenerate: {
>     //     email: 'email.address@domain.com',
>     //     // comma seperated list of domains
>     //     domains: 'website.com,www.website.com'
>     //   }
>     // },

>     docker: {
>            image: 'abernix/meteord:base',
>       // imagePort: 80, // (default: 80, some images EXPOSE different ports)
>     },

>     // This is the maximum time in seconds it will wait
>     // for your app to start
>     // Add 30 seconds if the server has 512mb of ram
>     // And 30 more if you have binary npm dependencies.
>     deployCheckWaitTime: 300,

>     // Show progress bar while uploading bundle to server
>     // You might need to disable it on CI servers
>     enableUploadProgressBar: true
>   },

>   mongo: {
>     port: 27017,
>     version: '3.4.1',
>     servers: {
>       one: {}
>     }
>   }
> };
```

## Docker
If you haven’t used docker yet:
- install docker from site
- cd into directory with the project
- build your docker image
    - `docker build -t {app name} .` 
        - make sure docker file is in the directory
        - period at end is important — tells this to work in current directory 
    - for local development
        - comment out `ADD . /home/ubuntu/app` with a `#` in Dockerfile
        - to run: `docker run -it --rm -p 3000:3000 -v "$PWD:/home/ubuntu/app" {app-name}`
    - for production
        - uncomment line: `ADD . /home/ubuntu/app`
        - to run: `docker run -it --rm -p 3000:3000 {app-name}`

## Checking logs
Run `mup logs -f` to get live logs from the droplet

## Where is the app?
Trying to access the app from the droplet? For most cases, you should not need to do this. Refer to the Meteor Up (mup) instructions for more information. However, if you really need to, ssh root@coffeecu.com. Then type “cd .. % cd opt”. The app will be in the coffeecu directory. The mongo setup is in the mongodb directory. 


## Email and Mailgun:
CoffeeCU runs of the Meteor email package. For a basic example of how it works, see https://github.com/middlelogic/emailMailgunExample. Note the Meteor.startup function is located in smtp.js for CoffeeCU. The private information (port, domain, password, etc). Is stored in settings.json

## Image Upload
This is the file path to the photos library: `/opt/coffeecu/current/bundle/upload`

Copies all current user photos to another directory:
`cp /opt/coffeecu/current/bundle/upload/*  /opt/coffeecu-photos`  

When photos get deleted after running map deploy, move them back with this command: 
`cp /opt/coffeecu-photos/* /opt/coffeecu/current/bundle/upload`

## Can't deploy because of an UglifyJS issue?
Try 'meteor remove ecmascript' and then 'meteor add ecmascript'
