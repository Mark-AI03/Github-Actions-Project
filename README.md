# Github-Actions-Project

## Steps

actions-runner is the folder containing the program that lets your ec2 VM do work for GitHub.

config.sh: it tells github to register my EC2 VM to be considered as one of my runners.



1. I set up the project files and publish a new repository.
2. I clone it, write the .github workflow yaml file
3. I set up the shared runner
4. Now i create a custom runner
- I go to Actions--> runner (it contains commands to turn this VM into our runner)
- set up MobaXterm
- Syntax to add:
sudo apt update

create directory
~ mkdir actions-runner && cd actions-runner

Download the latest runner package
~ curl -o actions-runner-linux-x64-2.338.2.tar.gz -L https://github.com/actions/runner/releases/download/v2.338.2/actions-runner-linux-x64-2.338.2.tar.gz

Extract installer
~ tar xzf ./actions-runner-linux-x64-2.338.2.tar.gz

remove the tar file after downloading
rm tar file

configure the config.sh



5. Create a new VM
6. Install Docker
enter these syntax:
- sudo usermod -aG docker $USER — adds your current Ubuntu user to the docker group. That lets you run Docker commands without putting sudo before them.
- newgrp docker — applies that new group membership to your current terminal session.


7. Install Sonarqube
- docker run -d --name sonar -p 9000:9000 sonarqube:lts-community — downloads the SonarQube image if needed, creates a container named sonar, and starts it in the background. -p 9000:9000 connects port 9000 on your EC2 machine to port 9000 inside the container.


8. start docker sonar

9. Create a token in sonar
Github-actions-tokens
squ_7d51ed162c75385ad92cdcf29b8bd10af89dd6ba

10. fetch the actions sonar from Sonarqube official documentation


