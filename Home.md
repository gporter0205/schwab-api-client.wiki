# Steps to use the schwab-api-client
1. Create a developer account and app at the [Schwab Developer Portal](https://developer.schwab.com/). See [User Registration](https://developer.schwab.com/user-guides/get-started/user-registration) for help creating an account and [Create an App](https://developer.schwab.com/user-guides/apis-and-apps/create-an-app) for help with app creation.  You will need the Client Id/App Key, Client Secret and redirect URL(s) from the app in subsequent steps.
----
2. Create or use an existing spring boot project. See the [Spring Quickstart](https://spring.io/quickstart) for help setting up a project.
----
3. If you are using Maven, include the schwab-api-client as a dependency in your _pom.xml_
```
    <dependency>
      <groupId>com.pangility</groupId>
      <artifactId>schwab-api-client</artifactId>
      <version>0.1.1</version>
    </dependency>
```
----
4. Copy _/src/main/resources/schwabapiclient.properties_ into your project resources directory.
----
5. Add the following entries into your application.yml:
```
schwab-api:
  oauth2:
    clientId: <YOUR-SCHWAB-CLIENT-ID>
    clientSecret: <YOUR-SCHWAB-CLIENT-SECRET>
    redirect-uri: <YOUR-SCHWAB-REDIRECT-URI>
```
----
6. 