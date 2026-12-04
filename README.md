# Maven Java Project with Jenkins Declarative Pipeline

## 1. Project Overview

This project demonstrates how to build and execute a simple Java application using Apache Maven and automate the process using a Jenkins Declarative Pipeline.

The pipeline integrates GitHub with Jenkins to clone the source code, build the Maven project, and execute the Java application.

## 2. Technologies Used

- Java 13
- Apache Maven
- Jenkins
- Git
- GitHub
- Ubuntu Linux
- AWS EC2
- Docker
- Tree

## 3. Project Directory Structure

declarative_pipeline/
│
├── pom.xml
└── src/
    └── main/
        └── java/
            └── com/
                └── app/
                    └── App.java
                    
## 4. Application Details

The application is a simple Java program that prints messages to the console.

**App.java**
package com.app;

public class App {

    public static void main(String[] args) {

        System.out.println("Hello! Welcome to Maven Project");
        System.out.println("Maven build successful!");
        System.out.println("Learning Jenkins CI/CD");

    }
}

## 5. Maven Configuration

The project uses `pom.xml` to define project details and Java compiler settings.

- Group ID: Defined in pom.xml
- Artifact ID: declarative_pipeline_maven_jenkins_project
- Version: 1.0-SNAPSHOT
- Java Source Version: 13
- Java Target Version: 13

## 6. Maven Commands

**Clean previous build files**
mvn clean

**Compile Java source code**
mvn compile

**Build and package the application**
mvn clean package

**Execute the generated JAR**
java -cp target/declarative_pipeline_maven_jenkins_project-1.0-SNAPSHOT.jar com.app.App

## 7. Jenkins Declarative Pipeline

The Jenkins pipeline consists of three stages.

### Stage 1: Checkout

- Clones the project repository from GitHub.
- Retrieves the latest committed source code.

### Stage 2: Build

- Executes Maven build commands.
- Uses `mvn clean package`.
- Compiles Java code and generates the JAR file.

### Stage 3: Test

- Executes the generated JAR file.
- Verifies the Java application output.

## 8. CI Workflow

GitHub Repository
        |
        v
Jenkins Pipeline
        |
        v
Checkout Source Code
        |
        v
Maven Build
        |
        v
Generate JAR File
        |
        v
Execute Java Application
        |
        v
Successful Build

## 9. Expected Application Output

Hello! Welcome to Maven Project
Maven build successful!
Learning Jenkins CI/CD

## 10. Project Execution Screenshot

Add the screenshot of the successful Jenkins console output here.

## 11. Key Learnings

- Understanding Maven project structure.
- Configuring Maven using pom.xml.
- Understanding Maven build lifecycle.
- Integrating GitHub with Jenkins.
- Creating Jenkins Declarative Pipelines.
- Automating Java application builds.
- Executing Java applications through Jenkins.
- Troubleshooting package names, JAR paths, and Git synchronization.

## 12. Project Outcome

Successfully integrated GitHub, Maven, and Jenkins to automate the build and execution of a Java application using a Jenkins Declarative Pipeline.

## 13. Troubleshooting

During project implementation, multiple issues were encountered and resolved.

Refer to [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for detailed explanations of the errors, root causes, and solutions.
