README

FlyBeyond – Tomcat Multi-Environment CI/CD Deployment

1. Overview

This document describes the development and CI/CD deployment setup of the FlyBeyond Travel Booking System across four environments:

- DEV – Development environment.
- TEST – Testing environment.
- PRE-PROD – Pre-production environment.
- PROD – Production environment.

FlyBeyond is a Java-based web application developed using Java 17, JSP, Servlets, and MySQL.

The project implements a CI/CD pipeline using GitHub Actions, Maven, Apache Tomcat 9, and AWS EC2.

The main objective of this project is to automate application building, WAR file generation, artifact management, and deployment using GitHub Actions.

The pipeline builds the application using Maven, generates a WAR file, uploads the WAR as a GitHub Actions artifact, and deploys the application to the configured Tomcat environments.

The same generated WAR artifact is used by the deployment jobs.

Important: The four EC2 instances used during this project have been deleted. The deployment configuration is documented for reference, but the live AWS environments are currently unavailable.

2. Architecture

             Developer Code Changes
                       |
                       v
                 GitHub Repository
                       |
                       v
                 GitHub Actions
                       |
                       v
                  Build Application
                  Java 17 + Maven
                       |
                       v
                  Generate WAR File
                       |
                       v
                Upload WAR Artifact
                       |
                       v
                  Deploy to DEV
                       |
                       v
                  Deploy to TEST
                       |
                       v
                Deploy to PRE-PROD
                       |
                       v
                  Deploy to PROD
                       |
                       v
                 Apache Tomcat 9
                       |
                       v
              FlyBeyond Application

The deployment workflow contains five jobs:

1. Build
2. Deploy DEV
3. Deploy TEST
4. Deploy PRE-PROD
5. Deploy PROD

3. Environment Configuration

The project was planned with four separate AWS EC2 environments.

Environment| Purpose| Server
DEV| Development| AWS EC2
TEST| Application testing| AWS EC2
PRE-PROD| Pre-production validation| AWS EC2
PROD| Production| AWS EC2

Each environment was configured with its own Tomcat server and deployment URL.

Note: The previous EC2 instances have been deleted, so their old public IP addresses are no longer active.

3.1 Environment Configuration

The following configuration values were used by the deployment workflow through GitHub Actions Secrets.

Secret Name| Description
TOMCAT_URL_DEV| DEV Tomcat deployment URL
TOMCAT_USER_DEV| DEV Tomcat username
TOMCAT_PASS_DEV| DEV Tomcat password
TOMCAT_URL_TEST| TEST Tomcat deployment URL
TOMCAT_USER_TEST| TEST Tomcat username
TOMCAT_PASS_TEST| TEST Tomcat password
TOMCAT_URL_PRE_PROD| PRE-PROD Tomcat deployment URL
TOMCAT_USER_PRE_PROD| PRE-PROD Tomcat username
TOMCAT_PASS_PRE_PROD| PRE-PROD Tomcat password
TOMCAT_URL_PROD| PROD Tomcat deployment URL
TOMCAT_USER_PROD| PROD Tomcat username
TOMCAT_PASS_PROD| PROD Tomcat password

These values must be configured securely in GitHub repository secrets before running a live deployment.

4. Application Development and Local Configuration

4.1 Application Development

The FlyBeyond application was developed using:

- Java 17
- JSP
- Servlets
- HTML
- CSS
- MySQL
- Maven

The application includes the following modules:

1. Home
2. Destinations
3. User Registration
4. User Login
5. User Dashboard
6. Travel Booking
7. My Bookings
8. Contact

4.2 Database Configuration

The application uses MySQL to store travel booking information.

Database name:

flybeyond_db

The Java application connects to MySQL through:

src/main/java/com/flybeyond/util/DBConnection.java

The database connection is configured using JDBC and MySQL Connector/J.

Database credentials must not be committed to the public GitHub repository.

4.3 Local Application Testing

The application was tested locally using Apache Tomcat 9.

Local application URL:

http://localhost:8080/FlyBeyond/

The following functionalities were checked:

- Home page loading.
- Destination listing.
- User login.
- Dashboard access.
- Travel booking.
- Booking information display.

5. AWS EC2 and Tomcat Configuration

5.1 EC2 Instance Provisioning

AWS EC2 was used to create the cloud servers for the different deployment environments.

Implementation:

1. Log in to the AWS Management Console.
2. Open the EC2 service.
3. Launch an Ubuntu EC2 instance.
4. Configure the instance type.
5. Configure the security group.
6. Allow the required network ports.
7. Connect to the instance using SSH.
8. Install Java 17.
9. Install Apache Tomcat 9.
10. Start the Tomcat service.

The project used separate EC2 instances for DEV, TEST, PRE-PROD, and PROD.

5.2 Java and Tomcat Installation

Java 17 was configured as the application runtime.

Apache Tomcat 9 was used as the web application server.

Implementation:

1. Connect to the Ubuntu EC2 instance.
2. Install OpenJDK 17.
3. Configure Java environment variables.
4. Install Apache Tomcat 9.
5. Configure Tomcat permissions.
6. Start the Tomcat service.
7. Verify the service status.
8. Configure the Tomcat Manager deployment access.

Example service verification:

sudo systemctl status tomcat

Purpose:

To prepare the cloud server for Java WAR application deployment.

6. Maven Build Configuration

Apache Maven was used to build the FlyBeyond application.

The project contains a "pom.xml" file that defines application dependencies and build configuration.

The application was packaged as a WAR file.

Maven build command:

mvn clean verify

The generated WAR file is stored inside:

target/

Expected artifact:

FlyBeyond.war

Purpose:

To compile the Java application, verify the build, and generate a deployable WAR file.

7. GitHub Repository Configuration

The FlyBeyond application source code was maintained in GitHub.

Repository Name:

FlyBeyond-Travel-Booking

GitHub Repository:

https://github.com/Uma-Sankari6/FlyBeyond-Travel-Booking

The repository contains:

- Java source code.
- JSP pages.
- CSS files.
- Database scripts.
- Maven configuration.
- GitHub Actions workflow.
- Project documentation.
- Application screenshots.

Git commands used:

git status
git add .
git commit -m "Update FlyBeyond project"
git push origin dev

Purpose:

To store and maintain the application source code and workflow configuration in GitHub.

8. GitHub Actions CI/CD Workflow

GitHub Actions was used to automate the FlyBeyond application build and deployment process.

Workflow file location:

.github/workflows/build.yml

The workflow was configured with the following stages:

1. Checkout source code.
2. Configure Java 17.
3. Build the application using Maven.
4. Upload the WAR artifact.
5. Download the WAR artifact in deployment jobs.
6. Deploy to DEV.
7. Deploy to TEST.
8. Deploy to PRE-PROD.
9. Deploy to PROD.

8.1 Workflow Trigger

The workflow was configured to execute when changes were pushed to its configured GitHub branch.

The deployment branch must match the branch configured in the YAML file.

8.2 Build Job

The build job performs the following operations:

1. Checks out the repository.
2. Sets up Java 17.
3. Runs the Maven build.
4. Executes verification.
5. Generates the WAR file.
6. Uploads the WAR file as a workflow artifact.

8.3 Deployment Jobs

The deployment jobs use the generated WAR artifact.

Job| Deployment environment
build| Build and package
deploy-dev| DEV
deploy-test| TEST
deploy-pre-prod| PRE-PROD
deploy-prod| PROD

The deployment process uses the Tomcat Manager application and GitHub Secrets.

Purpose:

To automate application building and deployment through GitHub Actions.

9. Tomcat Multi-Environment Deployment

9.1 DEV Deployment

The DEV environment was used for initial application deployment and testing.

Implementation:

1. Build the application using Maven.
2. Upload the WAR artifact.
3. Download the artifact in the DEV deployment job.
4. Connect to the configured Tomcat Manager URL.
5. Deploy the FlyBeyond WAR file.
6. Verify the application URL.

9.2 TEST Deployment

The TEST environment was used for application testing.

Implementation:

1. Download the generated WAR artifact.
2. Use the configured TEST Tomcat credentials.
3. Deploy the WAR file.
4. Verify the deployment result.
5. Test the application functionality.

9.3 PRE-PROD Deployment

The PRE-PROD environment was used for pre-production validation.

Implementation:

1. Download the WAR artifact.
2. Use the PRE-PROD Tomcat configuration.
3. Deploy the application.
4. Verify the deployment result.
5. Perform application validation.

9.4 PROD Deployment

The PROD environment was configured for production deployment.

Implementation:

1. Download the generated WAR artifact.
2. Use the PROD Tomcat configuration.
3. Deploy the WAR file.
4. Verify the deployment result.
5. Check application availability.

Purpose:

To understand how a Java web application can be deployed across multiple environments using a CI/CD pipeline.

10. GitHub Actions Build and Deployment Verification

The GitHub Actions workflow was executed through the repository's Actions tab.

Implementation:

1. Open the FlyBeyond GitHub repository.
2. Select the Actions tab.
3. Open the FlyBeyond workflow.
4. Select the latest workflow execution.
5. Check the Build job.
6. Check the Deploy DEV job.
7. Check the Deploy TEST job.
8. Check the Deploy PRE-PROD job.
9. Check the Deploy PROD job.
10. Verify the workflow results.

During the recorded successful workflow execution, five jobs completed successfully:

- Build
- Deploy DEV
- Deploy TEST
- Deploy PRE-PROD
- Deploy PROD

Purpose:

To verify the configured CI/CD workflow execution.

Important: A successful workflow run confirms that its jobs completed. It does not independently prove that every application feature worked in all four environments.

11. Application Output Verification

The FlyBeyond application was tested using the browser.

Local testing URL:

http://localhost:8080/FlyBeyond/

Application verification included:

1. Open the Home page.
2. Navigate to Destinations.
3. Verify the destination listings.
4. Open the Login page.
5. Login to the application.
6. Verify the Dashboard.
7. Open the Booking page.
8. Select a travel destination.
9. Submit a booking.
10. Verify the booking information.

The DEV application was also tested during the AWS deployment work.

Purpose:

To verify the application interface and its main booking functionalities.

12. Screenshots and Deployment Evidence

The following screenshots can be stored in the repository under the "Screenshots/" folder.

Create the following folder structure:

Screenshots/
│
├── Home.png
├── Destinations.png
├── Login.png
├── Dashboard.png
├── Booking.png
├── Booking-Success.png
├── My-Bookings.png
├── Register.png
├── GitHub-Repository.png
├── Maven-Build.png
├── GitHub-Actions.png
└── Tomcat-Deployment.png

12.1 Home Page

File: "Screenshots/Home.png"

Capture the FlyBeyond home page.

12.2 Destinations Page

File: "Screenshots/Destinations.png"

Capture the destination listing page.

12.3 Login Page

File: "Screenshots/Login.png"

Capture the user login page.

12.4 Dashboard

File: "Screenshots/Dashboard.png"

Capture the user dashboard after login.

12.5 Booking Page

File: "Screenshots/Booking.png"

Capture the travel booking form.

12.6 Booking Success

File: "Screenshots/Booking-Success.png"

Capture the booking confirmation page.

12.7 My Bookings

File: "Screenshots/My-Bookings.png"

Capture the user's booking information.

12.8 GitHub Repository

File: "Screenshots/GitHub-Repository.png"

Capture the FlyBeyond GitHub repository.

12.9 Maven Build

File: "Screenshots/Maven-Build.png"

Capture the successful Maven build output.

12.10 GitHub Actions

File: "Screenshots/GitHub-Actions.png"

Capture the GitHub Actions workflow execution.

12.11 Tomcat Deployment

File: "Screenshots/Tomcat-Deployment.png"

Capture the available Tomcat deployment evidence.

Evidence note: Use actual screenshots from the project. Do not represent example images or old server screenshots as current live deployment evidence.

13. Operational Checklist

Application Development

- [x] Java 17 configured.
- [x] JSP pages developed.
- [x] Servlets configured.
- [x] MySQL database configured.
- [x] Maven project configured.
- [x] Application tested locally.

GitHub Configuration

- [x] GitHub repository created.
- [x] Source code uploaded.
- [x] Git branches configured.
- [x] GitHub Actions workflow created.
- [x] Maven build configured.
- [x] WAR artifact upload configured.

AWS and Tomcat

- [x] AWS EC2 environments were created.
- [x] Java 17 installed on the servers.
- [x] Tomcat 9 configured.
- [x] Tomcat deployment configuration prepared.
- [x] DEV application tested.

CI/CD Pipeline

- [x] Build job configured.
- [x] DEV deployment job configured.
- [x] TEST deployment job configured.
- [x] PRE-PROD deployment job configured.
- [x] PROD deployment job configured.
- [x] Recorded workflow execution completed successfully.

Current infrastructure status:

- [x] Four EC2 instances deleted after the deployment exercise.
- [ ] Live AWS deployment currently available.
- [ ] Current public IP addresses available.

14. Security Considerations

1. Never commit passwords or database credentials to GitHub.
2. Never expose AWS access keys or secret keys.
3. Store deployment credentials in GitHub Secrets.
4. Use strong Tomcat Manager credentials.
5. Restrict public access to server management ports.
6. Configure AWS Security Groups carefully.
7. Avoid sharing private keys in public repositories.
8. Remove unused GitHub secrets when no longer required.
9. Rotate credentials that have been exposed.
10. Use appropriate access permissions for production environments.

15. Final Project Architecture

The complete FlyBeyond application development and deployment process follows this sequence:

Java 17
   |
   v
JSP + Servlets
   |
   v
MySQL Database
   |
   v
Maven Build
   |
   v
WAR File
   |
   v
Git + GitHub
   |
   v
GitHub Actions
   |
   v
AWS EC2
   |
   v
Apache Tomcat 9
   |
   v
FlyBeyond Travel Booking System

16. Final Project Outcome

The FlyBeyond Travel Booking System was developed using Java 17, JSP, Servlets, MySQL, and Maven.

The application source code was uploaded to GitHub.

GitHub Actions was configured to automate the Maven build process, generate the WAR artifact, and deploy the application to the configured Tomcat environments.

The recorded workflow execution completed successfully across five jobs.

The DEV application was tested, and the main travel booking functionalities were verified.

The four AWS EC2 instances used during the project were subsequently deleted. The source code and project documentation remain available in GitHub.

17. Conclusion

This project provided practical knowledge of Java web application development and AWS DevOps automation.

It helped in understanding:

- Java web application development.
- MySQL database connectivity.
- Maven build automation.
- WAR file packaging.
- Git and GitHub source code management.
- GitHub Actions CI/CD automation.
- AWS EC2 server configuration.
- Apache Tomcat deployment.
- Multi-environment deployment concepts.

By implementing this project, the application build and deployment process was automated using GitHub Actions.

The project demonstrates how DevOps tools and AWS cloud infrastructure can be used to develop, build, and deploy a Java-based travel booking application.

---

Project Name: FlyBeyond – Travel Booking System

Technology: Java 17, JSP, Servlets, MySQL, Maven, Tomcat 9, GitHub Actions, AWS EC2

GitHub Repository: https://github.com/Uma-Sankari6/FlyBeyond-Travel-Booking

Documentation Status: Project development and deployment documentation.

Infrastructure Status: AWS EC2 instances deleted; repository and source code retained.
