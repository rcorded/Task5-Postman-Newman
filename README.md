# Local API Testing with Postman & Newman
## Summary of Repo
This repository contains an automated API testing framework built with Postman and Newman. The tests are designed to run against a local mock REST API server (`yaml-server`). 

The test suite covers endpoints for `/products`, `/orders`, and `/users`, validating CRUD operations. It implements such QA practices:
* Strict **AAA (Arrange-Act-Assert)** pattern for script readability.
* Complex validation including JSON Schema checks, pagination, and sorting parameters.
* Negative test cases.
* Fully automated CI/CD pipeline using GitHub Actions with GitHub Pages integration for test reporting.

## Requirements
To run this project locally, you need to have the following software installed on your machine:
* **Node.js** (v20.x or higher is recommended)
* **npm** (Node Package Manager)
* **Git** 

## Steps to Install
1. Clone this repository to your local machine:
    ```bash
    git clone https://github.com/rcorded/Task5-Postman-Newman
    ```

2. Navigate to the project directory:
    ```bash
    cd Task5-Postman-Newman
    ```


3. Install the required dependencies (this will install the local server, Newman, and the HTML Extra reporter):
    ```bash
    npm install
    ```

## Steps to Launch
To execute the tests locally, you need to run the API server and the testing suite in separate terminal windows (or background processes).

**Step 1: Start the local API server**

Open your terminal and run the following command. Keep this terminal open so the server continues running in the background.

```bash
npm run tern-on-api
```

**Step 2: Run the test suite**

Open a new terminal window in the same project directory and execute the Newman tests:

```bash
npm run test:api
```

This command will run the `store.collection.json` against the local API.

## Steps to Creating the Report

**Local Generation:**
The HTML report is generated automatically when you launch the tests using the `npm run test:api` command.
The process uses the `newman-reporter-htmlextra` library. Once the test run is complete, navigate to the newly created `testResults/` directory in the project root and open the `index.html` file in any web browser to view the detailed test results.

**Automated Generation (CI/CD):**
This repository is configured with a GitHub Actions workflow.

1. Upon every `push` or `pull_request` to the `main` branch, the pipeline automatically starts a virtual Ubuntu environment, launches the mock API server, and runs the Newman test collection.
2. The HTML report is automatically generated and deployed to the `gh-pages` branch.
3. You can view the live, always-up-to-date test report via GitHub Pages at: `https://rcorded.github.io/Task5-Postman-Newman/`

