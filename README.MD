# MyTodo

A simple Flask-based Todo application for managing tasks. Add, update, delete, mark as done, and list todos conveniently. This is a straightforward Todo application designed for managing tasks efficiently. It provides essential features to help users organize their daily activities.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#Screenshots)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Guidelines](#Guidelines)
- [License](#license)

## Overview

This user-friendly application, built with Flask and Bootstrap, can be customized to fit your needs. You can easily edit and adapt it for your own projects. Feel free to explore and make it your own. If you have any questions or would like to collaborate, contact me.
This is a straightforward Todo application designed for managing tasks efficiently. It provides essential features to help users organize their daily activities.

## Features

- Add Todo: Easily add new tasks to your list.
- Update Todo: Edit existing tasks as needed.
- Delete Todo: Remove tasks that are no longer needed.
- Mark as Done: Mark tasks as completed.
- List Todos: View all tasks in a list format for quick reference.

## Screenshots

- Add Todo
![App Screenshot](app/static/img/home.png)

- Update Todo
![App Screenshot](app/static/img/update.png)

- How to use
![App Screenshot](app/static/img/use.png)

## Requirements

- List dependencies and requirements needed to run the project is defined in requirements file.
- Use below instructions for setting up a development environment.

## Getting Started

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Pavankumar1299/MyTodo.git
   cd MyTodo
   ```

2. Set up a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Usage

1. Set any necessary environment variables: (optional but recommended when you create your new db)
   ```bash
   flask db init
   flask db migrate
   flask db update
   ```

2. Run the application:
 
   ```bash
   python run.py
   ```

3. Access the application in a web browser at `http://localhost:5000`

## Contributing

Contributions are welcome! Here's how you can contribute to improve the project:

1. Fork the repository and clone it locally.
    ```bash
    git clone https://github.com/Pavankumar1299/MyTodo.git
    cd MyTodo
    ```

2. Create a new branch for your feature or bug fix.
    ```bash
    git checkout -b feature/your-feature-name
    ```

3. Make changes and test thoroughly.

4. Commit your changes.
    ```bash
    git commit -am 'Add some feature or fix'
    ```

5. Push to your branch on GitHub.
    ```bash
    git push origin feature/your-feature-name
    ```

6. Submit a pull request detailing your changes and why they should be included.

7. Discuss and review your pull request with project maintainers.

8. After approval, your changes will be merged into the main repository.

## Guidelines
- Follow the coding style and conventions used in the project.
- Maintain clear and concise commit messages.
- Ensure all changes are properly tested.
- Help us maintain a friendly and inclusive community.


## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

my code
Steps to create Epics, Stories, and Issues in Jira and Connecting Git to Jira.
We will cover:
1.	Setting up the Project
2.	Creating the Epic, Story, and Issue
3.	Connecting Git (GitHub) to Jira
4.	Creating the Branch & Code via Jira (No commands)
5.	Viewing the final result
________________________________________
Phase 1: Create the Jira Project
1.	Log in to Jira.
2.	Click Projects in the top menu -> Create project.
3.	Choose Scrum or Kanban (Scrum is better for Stories/Epics).
4.	Select Use template.
5.	Choose Company-managed or Team-managed.
o	Recommendation: Choose "Team-managed" for a simpler start.
6.	Name your project (e.g., "Web App One").
7.	Take note of your Key (e.g., WEB). All your tickets will start with WEB-.
________________________________________
Phase 2: Create Epic, Story, and Task
Now we build the hierarchy of work.
Step A: Create the Epic (The Big Goal)
1.	Click the blue Create button at the top.
2.	Issue Type: Select Epic.
3.	Summary: "User Interface Overhaul".
4.	Click Create.
Step B: Create the Story (The Feature)
1.	Click Create again.
2.	Issue Type: Select Story.
3.	Summary: "Create Homepage Header".
4.	Description: "As a user, I want to see a header so I can navigate."
5.	Parent / Epic Link: Select "User Interface Overhaul".
6.	Click Create.
7.	IMPORTANT: Note the Issue Key for this story (e.g., WEB-5). You will need to open this ticket.
Step C: Create a Bug (The Issue)
1.	Click Create.
2.	Issue Type: Select Bug.
3.	Summary: "Logo alignment is off".
4.	Click Create.
________________________________________
Phase 3: Connect Jira to GitHub (The "Bridge")
You only do this once. You must link them so the "Create Branch" button works.
1.	In Jira, click Apps -> Explore more apps.
2.	Search for "GitHub for Jira".
3.	Click Get app -> Get it now.
4.	Once installed, click Get Started.
5.	Follow the prompts to Connect GitHub organization.
6.	Select the repository you want to use (or select "All repositories").
________________________________________
Phase 4: The "No-Command" Workflow
Now we will do the work using the Jira interface to start.
1. Create Branch from Jira
1.	Open the Story you created earlier (WEB-5).
2.	Look for the Development panel on the right side.
3.	Click the link that says Create branch.
4.	This opens a page (in Jira or GitHub):
o	Repository: Select your connected repo.
o	Branch Name: Jira auto-fills this (e.g., feature/WEB-5-create-homepage-header).
o	Source: main.
5.	Click Create branch.
o	Jira has now told GitHub to create this branch for you.
2. Create the File (In GitHub Web UI)
1.	Click the link to the new branch to open it in GitHub.
2.	Click Add file -> Create new file.
3.	File name: header.html.
4.	Content: <h1> This is the Header </h1>.
5.	Commit changes:
o	In the commit message box, type: WEB-5 Created the header file.
o	Crucial: Ensure the ticket key (WEB-5) is in the message.
o	Click Commit changes.
3. Create Pull Request
1.	In GitHub, click the Pull Requests tab.
2.	Click New pull request.
3.	Compare base: main with compare: feature/WEB-5....
4.	Click Create pull request.
5.	Title: WEB-5: Ready for review.
6.	Click Create pull request.
________________________________________

Phase 5: See the Diff in Jira (The Result)
1.	Go back to your Jira tab and open the story WEB-5.
2.	Refresh the page.
3.	Look at the Development panel on the right.
4.	You will see:
o	Branches: 1 link.
o	Commits: 1 link.
o	Pull requests: 1 link (Status: OPEN).
5.	Click on Pull requests.
o	It shows the status, who is reviewing it, and if you click the ID, it takes you straight to the Diff (the code changes) in GitHub.

Here is the complete step-by-step guide to setting up Jenkins to automatically build your project whenever you push code to Git, using a Pipeline with distinct Stages.
Phase 1: Prepare Jenkins
Prerequisite: You have Jenkins installed and running.
1.	Install Plugins:
o	Go to Manage Jenkins -> Plugins -> Available Plugins.
o	Search for and install:
	Git
	Pipeline
	GitHub Integration (if using GitHub) or GitLab Plugin (if using GitLab).
o	Restart Jenkins if required.
________________________________________
Phase 2: Create the Pipeline Job
1.	New Item:
o	Click New Item on the Jenkins dashboard.
2.	Name & Type:
o	Enter a name (e.g., My-Web-App-Build).
o	Select Pipeline.
o	Click OK.
3.	Configure Triggers (The "Auto" Part):
o	Scroll to Build Triggers.
o	Check the box:
	For GitHub: GitHub hook trigger for GITScm polling.
	For GitLab: Build when a change is pushed to GitLab.
________________________________________
Phase 3: Connect Git to Jenkins (The "Source")
In the same configuration page, scroll down to the Pipeline section.
1.	Definition: Select Pipeline script from SCM (This is best practice).
2.	SCM: Select Git.
3.	Repository URL: Paste your Git repo URL (e.g., https://github.com/username/my-repo.git).
4.	Credentials:
o	Click Add -> Jenkins.
o	Enter your Git username and Personal Access Token (Password often doesn't work anymore).
o	Select these credentials.
5.	Branch Specifier: Change */master to */main (if your main branch is named 'main').
6.	Script Path: Leave as Jenkinsfile.
7.	Click Save.
________________________________________
Phase 4: Create the Pipeline Stages (The Jenkinsfile)
Now you need to tell Jenkins what to do. You do this by creating a file named Jenkinsfile in your Git repository (not in Jenkins).
1.	Go to your project folder on your computer.
2.	Create a file named Jenkinsfile (no extension).
3.	Paste this code (The Stages):
Groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from Git...'
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building the application...'
                // Example: sh 'mvn clean install' or sh 'npm install'
                sh 'echo "Simulating Build Process..."' 
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running Unit Tests...'
                // Example: sh 'npm test'
                sh 'echo "Tests Passed!"'
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deploying to Staging Server...'
                sh 'echo "Deployed successfully!"'
            }
        }
    }
}
4.	Commit and Push this file to Git:
Bash
git add Jenkinsfile
git commit -m "Added Jenkinsfile with Build, Test, Deploy stages"
git push origin main
________________________________________

Phase 5: Set up Ngrok
1.	Download Ngrok: Go to ngrok.com and download the version for your OS.
2.	Unzip/Install: Unzip it.
3.	Run Ngrok:
o	Open your terminal/command prompt.
o	Run the following command (assuming Jenkins is on port 8080):
Bash
ngrok http 8080
4.	Get the URL:
o	Ngrok will show a status screen. Look for the line that says Forwarding.
o	Copy the HTTPS URL. It will look like: https://a1b2-c3d4.ngrok-free.app
________________________________________
Phase 6: Update GitHub Webhook
Now tell GitHub to send the signal to the Ngrok tunnel instead of localhost.
1.	Go to your GitHub Repository.
2.	Click Settings -> Webhooks.
3.	Click Edit on your existing webhook (or Add new).
4.	Payload URL:
o	Paste your Ngrok URL and append /github-webhook/.
o	Correct Format: https://a1b2-c3d4.ngrok-free.app/github-webhook/
5.	Content type: application/json.
6.	Click Update webhook.
________________________________________
Phase 7: Test the Full Flow
Now, let's watch the magic happen.
1.	Make a Change:
o	Edit your index.html file (or any file) in your computer.
o	git add .
o	git commit -m "Update homepage title"
2.	Push:
o	git push origin main
3.	Watch Jenkins:
o	Go to your Jenkins Dashboard immediately.
o	You should see a new build Automatically Start in the "Build History" on the left.
4.	View Stages:
o	Click on the build number (e.g., #1).
o	Click Pipeline Console or Stage View.
o	You will see the visual boxes for Checkout -> Build -> Test -> Deploy turning green one by one.
________________________________________
 
Solution for Question 2
Task: Automate build and packaging of an Employee Management application using GitHub Actions.
Step 1: Create the Application & Dockerfile (Pre-requisite)
Before pushing to GitHub, you need the "code" and instructions on how to package it (Dockerfile).
1.	Create a folder named employee-app.
2.	Create a dummy application file (app.py or index.html):
Bash
echo "<h1>Employee Management System</h1>" > index.html
3.	Create a Dockerfile (no extension) inside the folder:
Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
Step 2: Push Application Code to GitHub
Run these commands in your terminal inside the employee-app folder:
1.	Initialize Git:
Bash
git init
2.	Add files and commit:
Bash
git add .
git commit -m "Initial commit of Employee App"
3.	Link to your GitHub repository (create a new repo on GitHub first):
Bash
git remote add origin https://github.com/<your-username>/employee-app.git
git branch -M main
git push -u origin main
Step 3: Configure GitHub Actions Workflow
You need to create a YAML file that tells GitHub what to do.
1.	In your GitHub repository, click on the Actions tab.
2.	Click "set up a workflow yourself".
3.	Name the file main.yml and paste the following code:
YAML
name: Build and Package Employee App

on:
  push:
    branches: [ "main" ]

jobs:
  build-and-package:
    runs-on: ubuntu-latest

    steps:
      # 1. Checkout the code from the repo
      - name: Checkout Code
        uses: actions/checkout@v3

      # 2. Login to Docker Hub (Required to push)
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_ACCESS_TOKEN }}

      # 3. Build the Application (Simulated)
      - name: Build Application
        run: echo "Building Employee Management Application..."

      # 4. Build Docker Image using your username
      - name: Build Docker Image
        run: docker build -t pavankumargit/dept-website:latest .

      # 5. Push the Image to Docker Hub
      - name: Push to Docker Hub
        run: docker push pavankumargit/dept-website:latest

      # 6. Verify Image locally on the runner
      - name: Verify Image
        run: docker images
4.	Click Commit changes.
Step 4: Verify the Pipeline
1.	Go to the Actions tab in your GitHub repository.
2.	You will see a workflow run listed (e.g., "Build and Package Employee App").
3.	Click on it -> Click build-and-package.
4.	You should see green checkmarks next to "Build Application" and "Build Docker Image", confirming the pipeline ran successfully.
________________________________________
Solution for Question 3
Task: Deploy a web application (Nginx) in a Docker container on the Cloud (AWS EC2).
Step 1: Launch an EC2 Instance
1.	Log in to the AWS Management Console.
2.	Navigate to EC2 and click Launch Instance.
3.	Name: Docker-Web-Server.
4.	AMI (OS): Select Amazon Linux 2023 (or Amazon Linux 2).
5.	Instance Type: Select t2.micro (Free tier eligible).
6.	Key Pair: Select an existing key pair or create a new one (download the .pem file).
7.	Network Settings (Crucial Step):
o	Click "Edit".
o	Allow SSH traffic from "My IP" (Port 22).
o	Allow HTTP traffic from the internet (Port 80) – This is required to access the browser later.
8.	Click Launch Instance.
Step 2: Connect and Install Docker
1.	Select the running instance and click Connect (or use SSH via terminal).
2.	Run the following commands to install Docker:
Bash
# 1. Update the server
sudo yum update -y

# 2. Install Docker
sudo yum install -y docker

# 3. Start the Docker service
sudo systemctl start docker
sudo systemctl enable docker

# 4. Give your user permission to run docker without 'sudo'
sudo usermod -aG docker ec2-user

(Note: You may need to log out and log back in for group changes to take effect, or just use sudo for the commands below).
Step 3: Pull a Sample Docker Image
Pull the Nginx image as requested in the question tasks.
Bash
sudo docker pull nginx
Step 4: Run the Container
Run the container and map the ports (Container Port 80 to Server Port 80).
Bash
sudo docker run -d -p 80:80 --name my-web-app nginx
•	-d: Runs in detached mode (background).
•	-p 80:80: Maps port 80 of the EC2 instance to port 80 of the container.
Step 5: Access via Browser (Expected Outcome)
1.	Go back to the AWS Console.
2.	Copy the Public IPv4 address of your instance (e.g., 54.123.45.67).
3.	Open a web browser (Chrome/Edge) and paste the IP address.
4.	Result: You will see the "Welcome to nginx!" default page.
________________________________________
 
Paper Reference: The paper containing "Create a Dockerfile" and "Push image to EC2". Task: Host a website using a custom Docker image created locally.
Step 1: Create a Dockerfile for a Static Website
On your local machine (or wherever you are building):
1.	Create a project folder:
Bash
mkdir my-college-site
cd my-college-site
2.	Create a simple HTML file (index.html):
HTML
echo "<h1>Department Website</h1>" > index.html
3.	Create the Dockerfile:
Dockerfile
# Use Nginx as the base image
FROM nginx:alpine
# Copy our html file to the nginx hosting directory
COPY index.html /usr/share/nginx/html/index.html
Step 2: Build Docker Image Locally
Run the build command inside your folder:
Bash
docker build -t pavankumargit/department-website .
Step 3: Push Image to EC2
Note: Since standard "push" usually implies a registry like Docker Hub, this is the standard industry method.
Method A: Using Docker Hub (Standard)
1.	Tag the image:
Bash
docker tag department-website yourusername/department-website
2.	Push to Docker Hub:
Bash
docker push yourusername/department-website
3.	On the EC2 Instance:
Bash
docker pull yourusername/department-website
(Alternative "Offline" Method: If you cannot use Docker Hub, you can save the image to a file)
1.	docker save -o website.tar department-website
2.	scp -i key.pem website.tar ec2-user@<IP_ADDRESS>:~
3.	On EC2: docker load -i website.tar
Step 4: Run Container and Verify
On the EC2 instance, run the container using the image you just transferred:
Bash
docker run -d -p 80:80 yourusername/department-website
Verification: Open the EC2 Public IP in a browser to see "Department Website".
________________________________________
 
Solution for Question 2 (Java Maven Build)
Objective: Automatically build a Java-based website using GitHub Actions whenever code is pushed.
Step 1: Set Up Java Project Locally
You need a basic Java project structure with a pom.xml file (since the question specifies "Maven").
1.	Create a project folder:
Bash
mkdir my-java-app
cd my-java-app
2.	Create a simple pom.xml file (This file tells Maven how to build the project).
3.	Initialize Git and commit your files:
Bash
git init
git add .
git commit -m "Initial Java Project"
Step 2: Push Code to GitHub
1.	Create a new repository on GitHub (e.g., java-auto-build).
2.	Link your local folder to GitHub:
Bash
git remote add origin https://github.com/<your-username>/java-auto-build.git
git branch -M main
git push -u origin main
Step 3: Create GitHub Actions Workflow
1.	Go to your repository on GitHub.
2.	Click the Actions tab.
3.	Search for "Java with Maven" and click Configure.
4.	GitHub will generate a YAML file (usually .github/workflows/maven.yml). Ensure it looks like this:
YAML
name: Java CI with Maven

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    # 1. Check out the code
    - uses: actions/checkout@v3
    
    # 2. Set up Java environment (JDK 11 or 17)
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
        cache: maven
        
    # 3. Run the Build Command
    - name: Build with Maven
      run: mvn -B package --file pom.xml

5.	Click Commit changes.
Step 4: Verify Automation
1.	Go back to the Actions tab.
2.	You will see a workflow named "Java CI with Maven" running.
3.	Click on it -> Click build.
4.	If successful, you will see a green checkmark next to "Build with Maven".
________________________________________
Solution for Question 3 (Serverless Static Website)
Objective: Host a low-cost static website using AWS S3 (Serverless).
Step 1: Create an S3 Bucket
1.	Log in to the AWS Console and search for S3.
2.	Click Create bucket.
3.	Bucket Name: Enter a unique name (e.g., my-college-project-2025).
4.	Uncheck "Block all public access":
o	Uncheck the box that says "Block all public access".
o	Check the warning box below it that says "I acknowledge that the current settings might result in this bucket... becoming public."
5.	Click Create bucket.
Step 2: Enable Static Website Hosting
1.	Click on the bucket you just created.
2.	Go to the Properties tab.
3.	Scroll to the very bottom to find Static website hosting.
4.	Click Edit.
5.	Select Enable.
6.	Index document: Type index.html.
7.	Click Save changes.
Step 3: Upload HTML Files
1.	Create a simple file named index.html on your computer:
HTML
<html>
  <body>
    <h1>My Low-Cost Static Website</h1>
  </body>
</html>

2.	Go to the Objects tab in your S3 bucket.
3.	Click Upload -> Add files -> Select your index.html.
4.	Click Upload.
Step 4: Set Bucket Permissions (Crucial Step)
To make the site visible to everyone, you need a Bucket Policy.
1.	Go to the Permissions tab.
2.	Scroll down to Bucket policy and click Edit.
3.	Paste the following policy (Replace YOUR-BUCKET-NAME with your actual bucket name):
JSON
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
        }
    ]
}
4.	Click Save changes.
Step 5: Access the Website
1.	Go back to the Properties tab.
2.	Scroll to the bottom (Static website hosting).
3.	You will see a Bucket website endpoint (e.g., http://my-college-project.s3-website.us-east-1.amazonaws.com).
4.	Click that link to see your live website.


