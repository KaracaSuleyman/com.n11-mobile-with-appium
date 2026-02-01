# n11.com Mobile Test Automation Framework 📱

[![Java](https://img.shields.io/badge/Language-Java-orange.svg)](https://www.oracle.com/java/)
[![Appium](https://img.shields.io/badge/Tool-Appium-red.svg)](http://appium.io/)
[![Maven](https://img.shields.io/badge/Build-Maven-blue.svg)](https://maven.apache.org/)
[![TestNG](https://img.shields.io/badge/Framework-TestNG-brightgreen.svg)](https://testng.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This project is a robust, scalable, and maintainable Mobile Automation Framework designed for the **n11.com** Android/iOS application. It leverages the **Page Object Model (POM)** design pattern to ensure high-quality test scripts and ease of maintenance.

## 🚀 Key Features

- **Design Pattern:** Implementation of Page Object Model (POM) for clean code and reusability.
- **Cross-Platform:** Prepared infrastructure for both Android and iOS automation.
- **Reporting:** Integrated with **Allure Report / Extent Reports** for detailed visual execution summaries.
- **Parallel Execution:** Support for running tests across multiple devices simultaneously using TestNG.
- **Explicit Waits:** Smart wait strategies to handle dynamic elements and prevent flaky tests.
- **Logs:** Comprehensive logging using Log4j for debugging and execution tracking.

## 🛠 Tech Stack

* **Language:** Java 17+
* **Automation Tool:** Appium (latest 2.x support)
* **Test Framework:** TestNG
* **Build Tool:** Maven
* **Client Library:** Appium Java Client
* **Reporting:** Allure Report / Extent Reports
* **Drivers:** UIAutomator2 (Android), XCUITest (iOS)

## 📁 Project Structure

```text
src
 ├── main
 │    └── java
 │         ├── pages          # Page Factory / Page Objects
 │         └── utils          # Reusable utilities (Config Reader, Driver Manager)
 ├── test
 │    └── java
 │         ├── tests          # Test cases
 │         └── base           # Setup and Teardown (BaseTest)
 └── resources
      ├── apps                # .apk or .ipa files
      ├── configurations      # config.properties
      └── testng.xml          # Test suites
