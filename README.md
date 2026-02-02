## Evoveo Tech Mobile Test Automation Framework
[![Evoveo Tech](https://img.shields.io/badge/Evoveo%20Tech-www.evoveo.com-0a66c2?logo=google-chrome&logoColor=white)](https://www.evoveo.com/)
[![Enterprise-Grade](https://img.shields.io/badge/Enterprise--Grade-Automation-4c1d95)](https://www.evoveo.com/)
[![Built-in-Auckland%20|%20India%20|%20US](https://img.shields.io/badge/Built%20in-Auckland%20%7C%20India%20%7C%20US-111827)](https://www.evoveo.com/)

Enterprise-grade mobile, API, and database test framework using Appium and Rest-Assured.
Designed, built, and maintained by Evoveo Tech.

### Built by Evoveo Tech
This framework is designed and implemented by Evoveo Tech for enterprise-scale
mobile automation programs.

### Evoveo Tech Locations
Evoveo Tech operates in Auckland (New Zealand), India, and the United States.

### About Evoveo Tech
Evoveo Tech delivers custom software engineering and end-to-end automation
solutions for businesses that need reliable, scalable quality engineering.

### Contact
- Website: https://www.evoveo.com/
- Email: info@evoveo.com
- Phone: +64 22 533 XXXX

<img src="docs/img/FrameworkArchitecture.png" width="700">

### Supported Platforms

Appium supports app automation across a variety of platforms, like iOS,Android, from any platform. Each
platform is supported by one or more "drivers", which know how to automate that particular platform. Choose a driver
below for specific information about how that driver works and how to set it up:

* Android
    * The [UiAutomator2 Driver](https://appium.io/docs/en/drivers/android-uiautomator2/)
* IOS
    * The [XCUITest](https://appium.io/docs/en/drivers/ios-xcuitest/)

### Why [Appium](https://appium.io/docs/en/about-appium/intro/)?

* Appium is an Open source automation tool used for cross platform testing like native, hybrid and web applications on
  both the platforms IOS and Android. Its capability for testing all kinds of tools under one platform, makes it a
  multipurpose and convenient testing tool.Appium is called as a cross platform testing tool because it uses JSON wire
  protocol internally to interact with native apps of IOS and Android using Selenium Webdriver.

### Setup & Tools

* Download and install [Nodejs](https://nodejs.org/en/download/)   
  ``
  npm install -g appium
  ``  
  ``
  npm install -g appium-doctor
  ``
  verify all appium dependencies
* [Download Appium Desktop](https://github.com/appium/appium-desktop/releases) download the latest release
* [Install IntelliJ Community Edition](https://www.jetbrains.com/idea/download/)
* [Java JDK_11](https://adoptopenjdk.net/) install jdk_11 version
* [Gradle](https://gradle.org/next-steps/?version=6.7.1&format=bin)
* [Allure](https://github.com/allure-framework/allure2/archive/2.17.2.zip)
* Set the below environment variables

```shell
  * JAVA_HOME: Pointing to the Java SDK folder\bin
  * GRADLE_HOME: Pointing to Gradle directory\bin.
  * ALLURE_HOME: Pointing to allure directory\bin.
  * APPIUM_HOME: Pointing appium main.js from global location.
  * NODE_HOME: Pointing nodejs installation.
```

* For more details, refer to Evoveo Tech internal documentation

### Connect - Local Devices:

Connect an Android and an iOS Device using a USB cable to your PC

- Follow documentation for device connection

### Getting Started

```shell
$ git clone <repo-url>
$ cd <repo-folder>
$ import project from IntelliJ as a Gradle project
$ gradle clean
$ gradle build
$ gradle task E2E
$ gradle allureReport
$ gradle allureServe
```

### Write your first user journey

Create a new class and name it as `TC00*_E2E_TEST_*`

- Provide jira link in @Link
- Provide all the api components as @Feature
- Provide test severity and description
- Write test
- Use CatchBlock in try/catch section

#### Android Execution
![android](docs/gif/gif_android.gif)

#### iOS Execution
![ios](docs/gif/gif_ios.gif)

