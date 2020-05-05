### Web

Testing is done using **Mocha**, **Selenium**, **JEST** and **Enzyme** on React side

####  Unit Tests

From the root directory, run command:

- `npm test -- --verbose`
- Press `a` to run all tests

#### Acceptance Tests
  Make sure to run the web app locally in another terminal before running acceptance tests

From the root directory, run command:

- `npm run ui-test`
- Chrome browser would execute automatically and run all tests

  > Note: To run tests against the dev or prod URLs, change `targetURL` in `XPaths.js`

### Back-end

Testing is done using **NUnit** and **Moq** for C#



- Open Visual Studio 2019
- Select Open Project
- Navigate to `SimpliPassApi` folder inside the project directory
- Open `SimpliPassApi.sln` file
- Select `SimpliPassApiTests` from the top
- Then select `SimpliPassApiTests - Unit Tests` from the top
- Build and Run
- Look at Test Results output at the bottom

### Mobile
Testing is done using **NUnit**, **Xamarin.UITest** and **Microsoft Test Framework**

####  Unit Tests and Integration Tests

- Open the `SimpliPassMobile.sln` in Visual studio.
- The Unit Test and Integration Test Projects are named as `SimpliPassMobile.UnitTests` and `SimpliPassMobile.IntegrationTests` respectively
- Build the Test Projects
- Open Test Explorer and select the tests to run
- If there are issues, make sure all the dependencies are installed for each test project

   > Note: Visual Studio's mac version does not support these testing frameworks, so these tests should be run on Windows

#### Acceptance Tests

Before building/running acceptance Tests (Important):

- Build and run the application at least once on the intended device
- Add an environment variable named as **ANDROID_HOME** with its correct installation path to locate the Android SDK correctly. Most likely: `Program Files (x86)\Android\android-sdk`
- Add an environment variable named as **JAVA_HOME** with its correct installation path to locate Microsoft open jdk (different from other jdks). Most likely: `Program Files\Android\jdk\microsoft_dist_openjdk_1.8.0.25`

- Restart your computer to update Registry with the environment variables

  > Note: Make sure to start an emulator before running acceptance tests

 To run acceptance tests:

- Macs might not allow to run tests on iOS showing a warning, so prefer a Windows computer and Android device
- Acceptance Test project is named as: `SimpliPassMobile.AcceptanceTests`, build it
- Open the test explorer and run the desired tests

   > Note: If there is any issue in building the Acceptance test project, make sure all the dependencies are installed and revisit the earlier instructions to troubleshoot

