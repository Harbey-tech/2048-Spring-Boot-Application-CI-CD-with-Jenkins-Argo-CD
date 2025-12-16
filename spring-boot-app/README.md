# Spring Boot based Java web application
 
This project demonstrates a complete CI/CD pipeline for a Java application, automating build, test, and deployment using Jenkins, Helm, Argo CD, and Kubernetes.

🛠 Tools & Technologies

CI/CD & GitOps: Jenkins, Argo CD

Container & Orchestration: Docker, Kubernetes (local/test cluster), Helm

Build & Test: Maven

Code Quality: SonarQube

Version Control: Git, GitHub

Pipeline Stages

Checkout – Pull code from Git repository

Build – Compile and package Java application using Maven

Unit Testing – Run JUnit and Mockito tests

Code Quality Analysis – SonarQube scan for maintainability, coverage, and bugs

Package Application – Build Docker image and tag with commit SHA

Deploy to Test Environment – Kubernetes deployment via Helm

Acceptance Testing – Run automated tests on deployed environment

Promote to Production – GitOps deployment using Argo CD

## Next Steps

### Configure a Sonar Server locally

```
System Requirements
Java 17+ (Oracle JDK, OpenJDK, or AdoptOpenJDK)
Hardware Recommendations:
   Minimum 2 GB RAM
   2 CPU cores
sudo apt update && sudo apt install unzip -y
adduser sonarqube
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.4.1.88267.zip
unzip *
chown -R sonarqube:sonarqube /opt/sonarqube
chmod -R 775 /opt/sonarqube
cd /opt/sonarqube/bin/linux-x86-64
./sonar.sh start
```

Hurray !! Now you can access the `SonarQube Server` on `http://<ip-address>:9000` 


