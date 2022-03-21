MSAL Java can be deployed to a number of web and application servers. Although the exact build and deployment steps will depend on your environment and existing set up, here are instructions for running our samples or your own an application using MSAL Java on some popular web/app servers.

### Build .war File Using Maven

All of our samples can be built using Maven. Navigate to the directory containing the pom.xml file for the project (typically the same as the main README if your trying to run our samples), and run the following Maven command:

`mvn clean package`

This should generate a .war file which can be run on a variety of web/app servers.

### Running on Apache Tomcat

(These instructions assume you have installed Tomcat on your system)

To run the sample on Tomcat:

1. In your Tomcat installation, ensure there is a <connector> entry in tomcat/conf/server.xml for the address you want to host your application on
   * By default, our samples just expect to connect to `http://localhost:8080` or `https://localhost:8443`, as defined in the app.homePage value in authentication.properties file

2. Copy the .war file you generated with Maven to the /webapps/ directory in your Tomcat installation, and start the Tomcat server

3. Once Tomcat starts, open your browser and navigate to whatever URL you defined in step 1, and you should be able to access the application

### Running on WebLogic 

(These instructions assume you have installed WebLogic and set up some server domain)

To deploy the sample to WebLogic via the web console:

1. Start the WebLogic server with DOMAIN_NAME\bin\startWebLogic.cmd

2. Navigate to the WebLogic web console in your browser, `http://localhost:7001/console`

3. Go to Domain Structure > Deployments, click Install, click upload your files, and find the .war file you built with Maven

4. Select Install this deployment as an application, click Next, click Finish, and then Save

5. Go back to Domain Structure > Deployments, and Start your application

6. Once the application starts, navigate to `http://localhost:7001/{whatever you named the application}/`, and you should be able to access the application

### Running on JBoss EAP 

(These instructions assume you have installed JBoss EAP)

To deploy the sample to JBoss EAP via the web console:

1. Start the JBoss server with %JBOSS_HOME%\bin\standalone.bat

2. Navigate to the JBoss web console in your browser, `http://localhost:9990`

3. Go to Deployments, click Add, and upload the .war you built (default settings should be fine)

4. Select the .war file you uploaded, click En/Disable, and Confirm to start the application

5. Once the application starts, navigate to `http://localhost:9990/{whatever you named the application}/`, and you should be able to access the application
