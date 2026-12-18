# EduQA
# Online Shopping Website Automated Testing (SauceDemo)

A modular UI test automation framework built with **Java 17**, **Selenium WebDriver**, **TestNG**, **Maven**, and **ExtentReports** following the **Page Object Model (POM)** design pattern. This project automates end-to-end user testing for an online shopping web application ([SauceDemo](https://saucedemo.com)) to verify core features automatically without manual clicking.

---

## Key Highlights
- **Page Object Model (POM):** Separates website element locators (`pages/`) from test logic (`tests/`) so UI changes can be updated in one place without breaking tests.
- **Automated End-to-End Workflows:** Covers smoke, functional, and regression test cases including valid login, locked-out/invalid login error messages, product price sorting, adding multiple items to the cart, and safe session logout.
- **Explicit Synchronization:** Uses `WebDriverWait` and `ExpectedConditions` to reliably handle dynamic elements without flaky `Thread.sleep()` calls.
- **Automated HTML Reporting & Screenshots:** Integrates **ExtentReports** with `TakesScreenshot` to generate interactive dark-themed HTML execution reports and automatically capture screenshots whenever a test fails.
- **One-Command Suite Execution:** Configured with **Maven Surefire** and `testng.xml` to execute all test classes cleanly from the terminal.

---

## Tech Stack
- **Language:** Java 17
- **Browser Automation:** Selenium WebDriver (`4.27.0`)
- **Test Runner & Assertions:** TestNG (`7.10.2`)
- **Build & Dependency Management:** Apache Maven (`maven-surefire-plugin`)
- **Reporting:** ExtentReports (`5.1.2`)

---

## Project Structure
```text
├── pom.xml                                        # Maven dependencies & Surefire plugin config
├── testng.xml                                     # TestNG suite configuration
└── src/test/java/com/vmedulife/qa/
    ├── base/
    │   └── BaseTest.java                          # WebDriver lifecycle, ExtentReports setup & failure screenshots
    ├── pages/
    │   ├── LoginPage.java                         # Login page locators & user actions
    │   └── DashboardPage.java                     # Product sorting, cart selection & logout actions
    └── tests/
        ├── LoginTest.java                         # Valid, locked-out & invalid password test cases
        └── DashboardWorkflowTest.java             # Price sorting, multi-item cart & logout test cases
```

---

## How to Run Locally

### Prerequisites
- Java 17+ installed
- Apache Maven installed
- Google Chrome installed

### Execute the Test Suite
1. Clone this repository:
   ```bash
   git clone <YOUR_GITHUB_REPO_URL>
   cd <YOUR_REPO_FOLDER_NAME>
   ```
2. Run all tests via Maven:
   ```bash
   mvn test
   ```
3. View the generated HTML test report:
   Open `test-output/ExtentReport.html` in any web browser to inspect step-by-step logs and failure screenshots.
