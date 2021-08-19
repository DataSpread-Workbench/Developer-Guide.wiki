

This setup instruction is intended to:
1. Assist developers in deploying front-end and back-end development environments.
2. Deploy DataSpread using docker to begin experiencing its features immediately.

Please note that the operating system used in this guide is **Ubuntu 20.04 LTS**.
   
# Docker
### Install git and Docker

To install git and docker, follow the instructions on the following website:

[Install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

[Install Docker Engine](https://docs.docker.com/engine/install/ubuntu/)

And you still need to install docker-compose by
```bash
sudo apt install docker-compose  # version 1.25.0-1
``` 
You can check if docker-compose is installed successfully by 
```bash
docker-compose --version   
# print: docker-compose version 1.25.0, build unknown
```
### Clone the DataSpread-WorkBench Repository
```bash
git clone https://github.com/DataSpread-Workbench/Deployment.git
```
### Docker Login

First, you have to create a new personal access token on GitHub. 

When selecting scope, make sure you check the box for **read:packages**

![](creatingToken.png)

[Creating Personal Access Token](https://docs.github.com/en/enterprise-server@3.1/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token)

Make sure the personal access token you just created has been copied and saved somewhere locally.

Then go back to Ubuntu and continue by

```bash
cd Deployment/
export CR_PAT=YOUR_TOKEN
echo $CR_PAT | sudo docker login ghcr.io -u GITHUB_USERNAME --password-stdin
# enter your password if needed
# if "Login Succeeded", then done
```
See [Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) for more information.

Now enter the following command
```bash
sudo docker-compose up
```
If there are no errors, you are ready to experiment with the features.

### Get ready for a try

Within the virtual machine, open a browser and navigate to **localhost:3000**. 

If everything goes according to plan, you will notice that DataSpread has been deployed.
