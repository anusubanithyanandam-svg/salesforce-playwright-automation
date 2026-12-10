# Salesforce CRM End-to-End Test Automation Framework (Playwright + JavaScript)

An end-to-end UI and API test automation framework built with **Playwright** and **JavaScript** to validate core **Salesforce CRM Lead Management** workflows. Designed using the **Page Object Model (POM)** architecture, programmatic authentication, data-driven testing, and **GitHub Actions CI/CD** integration.

---

## Key Features & Architecture

* **Page Object Model (POM):** Clean separation between UI locators/actions (`pages/`) and test assertions (`tests/`), improving maintainability across dynamic Salesforce Lightning Web Components (LWC).
* **Hybrid API + UI Authentication:** Uses **OAuth 2.0 JWT Bearer Flow** via Salesforce REST API to bypass UI login overhead and MFA bottlenecks, injecting session state directly into the browser context.
* **End-to-End Lead Lifecycle Coverage:**
  * Automated Lead creation, validation, and field updates.
  * Lead status progression and conversion to Account, Contact, and Opportunity records.
  * Negative validation and required-field error handling.
* **Resilient Locator Strategies:** Built with Playwright web-first assertions (`expect`), role/label-based locators, and dynamic wait handling tailored for Salesforce Shadow DOM and async Lightning rendering.
* **Data-Driven Execution:** Externalized test data sets (`test-data/`) for testing multiple lead profiles and boundary scenarios.
* **CI/CD & Reporting:** Automated test execution pipeline configured with **GitHub Actions**, generating HTML reports, screenshots, videos, and trace files on failure.

---

## Tech Stack

* **Automation Framework:** Playwright (`@playwright/test`)
* **Language:** JavaScript (ES6+ / Node.js)
* **Application Under Test:** Salesforce CRM (Lightning Experience / Trailhead Playground)
* **API & Auth:** Salesforce REST API, OAuth 2.0 JWT Flow
* **CI/CD:** GitHub Actions
* **Reporting & Debugging:** Playwright HTML Reporter, Trace Viewer

---

## Project Structure

```text
salesforce-playwright-automation/
├── .github/
│   └── workflows/
│       └── playwright.yml        # GitHub Actions CI/CD workflow
├── pages/
│   ├── LoginPage.js              # Salesforce login & session helpers
│   ├── LeadsPage.js              # Lead list view & creation locators/methods
│   └── LeadDetailsPage.js        # Lead editing, status updates & conversion actions
├── tests/
│   ├── lead-creation.spec.js     # E2E tests for creating and validating new Leads
│   └── lead-conversion.spec.js   # E2E tests for Lead qualification and conversion
├── utils/
│   └── salesforceAuth.js         # OAuth 2.0 JWT token & API session setup
├── test-data/
│   └── leadsData.json            # Externalized test data for data-driven scenarios
├── playwright.config.js          # Cross-browser, timeout, retry & reporter config
├── package.json                  # Project dependencies and npm test scripts
└── README.md                     # Framework documentation
