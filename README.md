🚀 Task 8 – Jenkins Maven Build

This repository contains a Java Maven project created as part of Task 8 in the DevOps Internship Program.
The task focuses on configuring and executing an automated build using Jenkins to demonstrate CI/CD fundamentals with Maven.

📌 Summary of Work Performed

📄 Developed a simple Java application: HelloWorld.java

🧱 Added Maven build configuration via pom.xml

🐳 Launched Jenkins using the official Docker image (jenkins/jenkins:lts)

⚙️ Configured Maven inside Jenkins using Global Tool Configuration

🛠 Created a Jenkins Freestyle Job

▶️ Executed Maven goals:

clean package


📝 Confirmed BUILD SUCCESS through Jenkins Console Output

📸 Added the successful build screenshot to the repository

🛠 Technologies Used
Technology	Purpose
Java (JDK)	Application implementation
Maven	Build & dependency management
Jenkins (Docker)	CI automation
Git / GitHub	Version control & repository management
📁 Repository Structure
hello-java-maven/
│
├── src/
│   └── main/
│       └── java/
│           └── HelloWorld.java
│
├── pom.xml
│
├── screenshots/
│   └── build-success.png
│
└── README.md

📸 Build Output

<img width="1366" height="768" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/12600037-ac46-4e5d-a46f-fc331ef96ccf" />

🎯 Key Learnings

Understanding Jenkins job creation and configuration

Integrating Maven within a CI environment

Automating Java project compilation and packaging

Reading and analyzing Jenkins job logs
