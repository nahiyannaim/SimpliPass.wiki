## Continuous Integration & Continuous Deployment

### Web

Deployment is automated using  AWS Amplify which automatically detects our front-end React app and has existing build tools (yaml) for it. Deployment is automatically triggered when there are any new pushes to dev or master branches. Dev and master are separately deployed from Github branches and there are also automated preview builds for Pull Requests to guarantee nothing broke before merging into develop. Preview builds gives us a custom URL for the specific PR code with the whole app deployed in it to test it entirely before merging into develop.


### Server 

Deployment is done with AWS Toolkit for Visual Studio on Elastic Beanstalk running on top of EC2

Platform:  Windows Server 2016 64-bit

### Mobile

- Clone Repo 
- Open Visual Studio 2019
- Select Open Project
- Navigate to `SimpliPassMobile` folder inside the project directory
- Open `SimpliPassMobile.sln` file
- Build and Run using the Android or iOS emulator in your machine

  > Note: **Android SDK** and **Xcode** must be installed on your machine to build Android and iOS apps.


