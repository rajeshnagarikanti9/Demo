# SonarQube Integration with Angular JavaScript Application


## 1. Project Overview

This Proof of Concept (POC) explains the implementation of SonarQube static code analysis for an Angular-based JavaScript application. The purpose of this setup is to analyze source code quality, identify security weaknesses, and improve maintainability before deploying the application into production environments.

The implementation includes:
- Setting up a Build Server for application preparation
- Installing and configuring SonarQube
- Integrating Angular application with SonarQube Scanner
- Executing source code quality analysis
- Reviewing generated reports and quality metrics


## 2. Purpose of the POC

The main objective of this POC is to validate the process of integrating SonarQube with an Angular JavaScript application and performing automated source code inspection.

### Goals
- Configure SonarQube in a Linux environment
- Set up Angular application build dependencies
- Analyze application source code using SonarQube Scanner
- Generate quality reports and dashboards
- Detect bugs, vulnerabilities, and maintainability issues


## 3. Environment Details

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| Build Tool | npm |
| Application Framework | Angular |
| Java Version | OpenJDK 17 |
| Node.js Version | 18+ |
| SonarQube Version | 10.x |
| Cloud Platform | AWS EC2 |


## 4. Architecture Overview

The implementation uses two separate servers:

### Build Server
The Build Server is responsible for:
- Cloning application source code from GitHub
- Installing Node.js and Angular dependencies
- Running the SonarQube scanner

### SonarQube Server
The SonarQube Server is responsible for:
- Hosting SonarQube dashboard
- Processing source code analysis
- Generating quality reports and metrics



## 5. Build Server Setup

### Step 1: Launch Build Server

Create an EC2 instance in AWS with the following configuration:

| Parameter | Value |
|---|---|
| Instance Name | Build-VM |
| Operating System | Ubuntu |
| Instance Type | t3.micro |
| RAM | 1 GB |
| Security Group Ports | 22 (SSH), 80 (HTTP) |

The server will be used for application setup and execution of the SonarQube scanner.

![preview](./Build-vm.png)


### Step 2: Connect to Server

Use SSH client to connect to the instance.

Example:
```bash
ssh -i key.pem ubuntu@<Public-IP>
```

![preview](./SSH-build.png)

### Step 3: Install Git

Verify whether Git is installed:

```bash
git --version
```
![preview](./git.png)
If Git is not available, install it:

```bash
sudo apt install git -y
```

Git is required to clone the Angular project repository from GitHub.

---

### Step 4: Clone Angular Application

Clone the Angular Calculator repository:

```bash
git clone https://github.com/saichander2311/AngularCalculator.git
```

Move into the project directory:

```bash
cd AngularCalculator
```

![preview](./clone.png)

![preview](./Angular-project.png)



### Step 5: Install Node.js and npm

Install Node.js and npm:

```bash
sudo apt install nodejs npm -y
```

Verify installation:

```bash
node -v
npm -v
```

Node.js is required to run Angular applications and npm is used to manage dependencies.

![preview](./npm&nodejs.png)

![preview](./version-npm&nodejs.png)

### Step 6: Install Angular CLI

Install Angular CLI globally:

```bash
sudo npm install -g @angular/cli
```

Verify installation:

```bash
ng version
```

Angular CLI helps in building and managing Angular projects.

![preview](./AngularCli.png)

![preview](./Version-AngularCli.png)



## 6. SonarQube Server Setup

### Step 1: Launch SonarQube Server

Create another EC2 instance with the following configuration:

| Parameter | Value |
|---|---|
| Instance Name | Sonar-VM |
| Operating System | Ubuntu |
| Instance Type | c7i-flex.large |
| RAM | 4 GB |
| Security Group Ports | 22 (SSH), 9000 (SonarQube) |

This server will host the SonarQube platform.

![preview](./sonar-vm.png)

![preview](./sonar-vm-con.png)


### Step 2: Install Java 17

Update packages and install Java:

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

Verify Java version:

```bash
java --version
```

Java is mandatory for SonarQube execution.

![preview](./java.png)

![preview](./java--v.png)

### Step 3: Download SonarQube

Download SonarQube package:

```bash
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.6.0.92116.zip
```

Install unzip utility:

```bash
sudo apt install unzip -y
```

Extract SonarQube package:

```bash
unzip sonarqube-10.6.0.92116.zip
```

![preview](./wget.png)

![preview](./unzip.png)

![preview](./unzip-sonar.png)

### Step 4: Configure Permissions

Change ownership permissions:

```bash
sudo chown -R ubuntu:ubuntu ~/sonarqube-10.6.0.92116
```

This avoids permission-related issues while running SonarQube.

![preview](./chmod.png)

### Step 5: Start SonarQube

Navigate to SonarQube bin directory and start service:

```bash
./sonar.sh start
```

Check status:

```bash
./sonar.sh status
```
![preview](./start-sonar.png) 

## 7. Access SonarQube Dashboard

Open browser:

```text
http://<SonarQube-IP>:9000
```

Default credentials:

| Username | Password |
|---|---|
| admin | admin |

After first login:
- Change default password
- Configure user authentication token

![preview](./sonar-web.png)

![preview](./sonar-homepage.png)


## 8. Generate SonarQube Token

Navigate to:

```text
Administration → Security → Users → Tokens
```

Generate a new token:
- Enter token name
- Select expiry date
- Generate and copy token

The token is required for scanner authentication.

![preview](./sonar-token.png)


## 9. Configure Angular Project for SonarQube

### Step 1: Install SonarQube Scanner

Inside Angular project directory:

```bash
npm install sonarqube-scanner --save-dev
```
![preview](./sonar-scanner.png)


### Step 2: Configure Scanner File

Create configuration file:

```text
sonar-project.properties
```

Add configuration:

```javascript
const sonarqubeScanner = require('sonarqube-scanner').default;

sonarqubeScanner(
{
  serverUrl: 'http://<Sonar-IP>:9000',
  token: 'Sonar-token',
  options: {
    'sonar.projectName': 'Angular-Calculator-App',
    'sonar.projectKey': 'angular-calculator-app',
    'sonar.sources': 'src',
    'sonar.sourceEncoding': 'UTF-8',
  }
},
() => process.exit()
);
```

This configuration connects the Angular application with SonarQube.

![preview](./scanner%20file.png)



## 10. Execute Source Code Analysis

Run the scanner:

```bash
node sonar-project.properties
```

The scanner sends application source code to SonarQube for analysis.

After successful execution:
- Reports are generated
- Quality metrics are updated
- Vulnerabilities and bugs are displayed

![preview](./execute-sonar.png)

![preview](./execute-sonar-sucess.png)

## 11. Verify Analysis Reports

Open SonarQube dashboard and verify:
- Quality Gate status
- Reliability metrics
- Security vulnerabilities
- Maintainability issues
- Code smells

The dashboard provides detailed insights about application quality.

![preview](./dashboard.png)
![preview](./qualitygate.png)
![preview](./relaibility.png)
![preview](./issue.png)


## 12. Benefits of Static Application Security Testing (SAST)

Static Application Security Testing helps identify issues directly from source code before deployment.

### Advantages
- Detects security weaknesses early
- Improves coding standards
- Reduces production failures
- Enhances maintainability
- Provides centralized quality monitoring


## 13. Challenges and Considerations

During implementation, the following considerations were observed:

- SonarQube requires adequate memory allocation
- Token security should be maintained carefully
- Large projects may require higher server specifications
- Regular scans are necessary for better quality tracking


## 14. Final Summary

This POC successfully demonstrated the integration of SonarQube with an Angular JavaScript application. The implementation validated that automated source code inspection can effectively identify bugs, maintainability concerns, and security weaknesses before deployment.

The setup also confirmed that SonarQube improves overall application quality by providing centralized monitoring, reporting dashboards, and detailed quality metrics.


