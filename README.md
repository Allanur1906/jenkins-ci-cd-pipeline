🚀 Jenkins CI/CD Pipeline Project

An automated Continuous Integration and Continuous Deployment (CI/CD) pipeline for building, analyzing, containerizing, and deploying a Java web application using Jenkins and Docker on AWS EC2.

⸻

📌 Overview

This project automates the software delivery process using a Jenkins CI/CD pipeline.

Whenever the pipeline is executed, it retrieves the source code from GitHub, compiles the application, performs code quality and dependency security checks, builds a Docker image, pushes it to Docker Hub, and deploys the application to an AWS EC2 instance.

The project demonstrates how multiple DevOps tools can work together to automate the application delivery lifecycle.

⸻

🏗️ Architecture

                    👨‍💻 Developer
                         |
                         ▼
                    📂 GitHub
                         |
                         ▼
                 ⚙️ Jenkins CI Pipeline
                         |
        ┌───────────────────────────────────┐
        │                                   │
        ▼                                   ▼
   🔨 Maven Build                     🔍 SonarQube
        │                                   │
        ▼                                   ▼
   🛡️ OWASP Scan                    Code Analysis
        │
        ▼
   📦 Build WAR File
        │
        ▼
   🐳 Build Docker Image
        │
        ▼
   ☁️ Push to Docker Hub
        │
        ▼
              ⚙️ Jenkins CD Pipeline
                         |
                         ▼
                  🐳 Pull Image
                         |
                         ▼
              🚀 Deploy Container
                         |
                         ▼
                    ☁️ AWS EC2
                         |
                         ▼
                 🌐 Web Application

⸻

🛠️ Technologies Used

Technology	Purpose
⚙️ Jenkins	Automates CI/CD pipelines
📂 Git	Version control
🐙 GitHub	Source code repository
☕ Java 21	Application runtime
📦 Maven	Build and dependency management
🔍 SonarQube	Code quality analysis
🛡️ OWASP Dependency-Check	Dependency vulnerability scanning
🐳 Docker	Containerization
🐋 Docker Hub	Docker image repository
☁️ AWS EC2	Application hosting

⸻

🔄 CI Pipeline

The Continuous Integration (CI) pipeline automates the build and validation process.

Pipeline Stages

Stage	Description
📥 Git Checkout	Retrieves application source code from GitHub
🔨 Compile	Compiles the Java source code using Maven
🔍 SonarQube Analysis	Analyzes code quality and identifies potential issues
🛡️ OWASP Scan	Checks project dependencies for known vulnerabilities
📦 Build Application	Builds the application and generates the WAR file
🔎 Verify WAR	Checks that the WAR artifact was successfully generated
📝 Create Dockerfile	Creates the Docker configuration for the application
🐳 Build Docker Image	Packages the application into a Docker image
📤 Push Docker Image	Uploads the image to Docker Hub
🚀 Trigger CD	Automatically starts the deployment pipeline

⸻

🚀 CD Pipeline

The Continuous Deployment (CD) pipeline deploys the latest Docker image to the EC2 instance.

Deployment Stages

1. 📥 Pull the latest Docker image from Docker Hub.
2. 🛑 Stop the previous running container.
3. 🗑️ Remove the previous container.
4. 🚀 Start a new container using the latest image.
5. 🔎 Verify that the container is running.

⸻

🐳 Docker

The application is packaged into a Docker image based on Apache Tomcat.

Docker Image

Docker Hub Repository:

🔗 allanur1906/cicd

Container Configuration

Configuration	Value
Base Image	Tomcat 9
Java Version	Java 21
Container Port	8080
EC2 Host Port	8081
Container Name	cicd

The application is deployed inside a Tomcat container.

⸻

☁️ AWS Deployment

The application is hosted on an Amazon EC2 instance.

Docker runs the application container, exposing port 8081 on the EC2 instance and forwarding traffic to port 8080 inside the container.

🌐 Access the Application

http://EC2-PUBLIC-IP:8081

⚠️ The EC2 Security Group must allow inbound traffic on TCP port 8081.

⸻

📁 Project Structure

Jenkins-CI-CD-Project/
│
├── 📄 Jenkinsfile
├── 📄 CD-Jenkinsfile
├── 🐳 Dockerfile
├── 📄 README.md
├── 📄 .gitignore
│
└── 📂 docs/
    └── 📂 screenshots/
        ├── CI_pipeline.png
        ├── CD_pipeline.png
        ├── CI_pipeline_output.png
        ├── CD_output.png
        ├── dockerhub.png
        └── deployed_app.png

⸻

⚙️ Jenkins Setup

🔧 Required Tools

Configure the following tools under Manage Jenkins → Tools:

* ☕ JDK 21
* 📦 Maven
* 🐳 Docker

🔌 Required Plugins

Install the following Jenkins plugins:

* Pipeline
* Git
* GitHub
* SonarQube Scanner
* OWASP Dependency-Check
* Workspace Cleanup

🔐 Required Credentials

Credential	Purpose
Docker Hub Username & Access Token	Authenticate and push Docker images
SonarQube Authentication Token	Authenticate SonarQube analysis

⸻

📸 Screenshots

🔄 CI Pipeline

🚀 CD Pipeline

📊 CI Pipeline Execution

📦 Docker Hub

🌐 Deployed Application

⸻

🎯 What I Learned

Through this project, I gained hands-on experience with:

* Building CI/CD pipelines using Jenkins
* Writing Jenkins Declarative Pipeline scripts
* Integrating Jenkins with GitHub
* Automating Java application builds using Maven
* Performing code quality analysis using SonarQube
* Scanning dependencies using OWASP Dependency-Check
* Building and managing Docker images and containers
* Pushing images to Docker Hub
* Deploying applications on AWS EC2
* Configuring AWS Security Groups
* Troubleshooting pipeline failures
* Understanding the complete CI/CD workflow

⸻

👨‍💻 Author

Allanur Yakubov

🎓 Aspiring Junior DevOps / Cloud Engineer

This project was created as a hands-on learning project to practice DevOps tools and automate the software delivery process.

⸻

⭐ If you find this project interesting, feel free to explore the repository!