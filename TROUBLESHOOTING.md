# Troubleshooting – Maven Java Project with Jenkins

This document records the issues encountered during the implementation of the Maven Java project using Jenkins and the steps taken to resolve them.

## Issue 1: Java ClassNotFoundException

**Error:**
Error: Could not find or load main class com.mycompany.app.App
Caused by: java.lang.ClassNotFoundException

**Root Cause:**

The Java package name used in the Jenkins execution command did not match the package name in the Java source code and groupId in pom.xml.

Initially, the Jenkins command (in Groovy Script) referenced:

com.mycompany.app.App

However, the actual Java package was:

package com.app;

**Resolution:**

Updated the Jenkins execution command to:

java -cp target/declarative_pipeline_maven_jenkins_project-1.0-SNAPSHOT.jar com.app.App

and updated the groupId in pom.xml to <groupId>com.app</groupId>

**Learning:**

The fully qualified Java class name must match the package declaration and class name in the source code.

---

## Issue 2: Understanding the Maven JAR Filename

**Problem:**

There was confusion about the JAR filename used in the Jenkins execution command.

**Root Cause:**

The generated JAR filename is based on the `artifactId` and `version` defined in `pom.xml`.

For example:

<artifactId>declarative_pipeline_maven_jenkins_project</artifactId>
<version>1.0-SNAPSHOT</version>

Maven generates:

declarative_pipeline_maven_jenkins_project-1.0-SNAPSHOT.jar

**Resolution:**

Verified the generated JAR filename using:

ls -l target/

Updated the Jenkins command to reference the correct JAR file.

**Learning:**

Always verify the generated JAR filename before executing the application.

---

## Issue 3: Jenkins Executed Old Java Code

**Error:**

Even after updating the Java package name locally, Jenkins continued showing:

ClassNotFoundException: com.app.App

**Root Cause:**

The changes were made in the local project directory but were not committed and pushed to GitHub.

The Jenkins pipeline cloned the repository from GitHub and therefore retrieved the older source code.

**Resolution:**

Executed the following Git commands:

git status
git add .
git commit -m "Updated Java package name"
git push origin main

After pushing the latest changes, triggered the Jenkins pipeline again using Build Now.

The application executed successfully.

**Learning:**

Local changes are not automatically reflected in GitHub or Jenkins. Changes must be committed and pushed before Jenkins can retrieve them from the remote repository.

---

## Issue 4: Understanding Java Package and Directory Structure

**Problem:**

There was confusion about whether the Java package name and directory name could be different.

**Root Cause:**

The package declaration and directory structure were initially inconsistent.

**Resolution:**

Updated the Java package declaration to match the existing directory structure.

Directory:

src/main/java/com/app/App.java

Java package:

package com.app;

**Learning:**

For this standard Maven project, maintain consistency between the Java package declaration and directory structure.

---

## Useful Troubleshooting Commands

| Command | Purpose |
|---|---|
| `git status` | Check modified files |
| `git add .` | Stage changes |
| `git commit -m "message"` | Commit changes |
| `git push origin main` | Push changes to GitHub |
| `mvn clean` | Remove previous build files |
| `mvn compile` | Compile Java source code |
| `mvn clean package` | Build and package the application |
| `ls -l target/` | Check generated JAR files |
| `find target/classes -name "*.class"` | Locate compiled Java classes |
| `jar tf filename.jar` | Inspect JAR contents |

## Final Outcome

Successfully resolved the package name mismatch, JAR filename confusion, and outdated source code issues.

The Maven project was successfully built and executed through the Jenkins Declarative Pipeline.

**Final Application Output:**

Hello! Welcome to Maven Project
Maven build successful!
Learning Jenkins CI/CD

**Project Status: SUCCESS**
