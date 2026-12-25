# Manual Software Testing – Test Case Repository

A practical collection of Excel-based test case documents prepared as part of learning and practising **Manual Software Testing**. This repository brings together test case design exercises and documentation for different levels of testing, including integration testing and system testing.

The main focus of this work is to understand how to convert application requirements and user actions into clear, structured, and verifiable test cases.

## Table of Contents

- [About the Project](#about-the-project)
- [Objectives](#objectives)
- [Repository Contents](#repository-contents)
- [Test Case Documentation Format](#test-case-documentation-format)
- [Testing Concepts Covered](#testing-concepts-covered)
- [Test Case Preparation Workflow](#test-case-preparation-workflow)
- [Test Case Execution and Result Recording](#test-case-execution-and-result-recording)
- [Tools and Technologies](#tools-and-technologies)
- [How to Use This Repository](#how-to-use-this-repository)
- [Learning Outcomes](#learning-outcomes)
- [Scope and Limitations](#scope-and-limitations)
- [Author](#author)

---

## About the Project

Software testing is an important part of the software development life cycle. It helps identify defects, verify that an application behaves as expected, and check whether the application satisfies its requirements.

This repository contains manually prepared test case documents in Microsoft Excel format. The workbooks are organised to represent test case practice and documentation across multiple testing activities.

Each test case is intended to describe a condition or scenario to be verified, the actions required to perform the test, the expected behaviour, and the result observed during execution.

This is a **manual testing documentation project**. The repository contains Excel workbooks; it is not an application source-code project or an automated test framework.

## Objectives

The objectives of this repository are to:

1. Understand the purpose of software testing and test case documentation.
2. Practise identifying test scenarios from application functionality and requirements.
3. Write test cases using simple, clear, and reproducible steps.
4. Identify suitable test data for different scenarios.
5. Define expected results before executing a test.
6. Record actual results and execution status.
7. Understand the role of integration testing in verifying interactions between modules.
8. Understand the role of system testing in validating the complete application.
9. Maintain test documentation in a structured spreadsheet format.
10. Develop a systematic approach to checking both expected and unexpected application behaviour.

## Repository Contents

The repository contains the following workbooks:

| File | Description |
|---|---|
| [`1_TestCase1.xlsx`](1_TestCase1.xlsx) | Initial test case workbook used for test case preparation and practice. |
| [`2_TestCaseAssignment.xlsx`](2_TestCaseAssignment.xlsx) | Test case assignment workbook containing additional documentation and practice work. |
| [`3_Integration_Testing_Test_Cases.xlsx`](3_Integration_Testing_Test_Cases.xlsx) | Workbook dedicated to integration testing test cases. |
| [`4_System Testing Test Cases.xlsx`](4_System%20Testing%20Test%20Cases.xlsx) | Workbook dedicated to system testing test cases. |

### 1. Test Case Practice

The initial workbooks provide a place to practise writing test cases in a structured format. The emphasis is on describing a scenario, specifying the test data, writing the expected output, and recording the result.

### 2. Integration Testing

Integration testing checks whether two or more modules or components work correctly when they interact.

The integration testing workbook is intended to document scenarios involving communication and data flow between connected parts of an application. The purpose is to identify issues that may not appear when individual modules are checked separately.

### 3. System Testing

System testing verifies the behaviour of the complete, integrated application against its expected requirements.

The system testing workbook is intended to document end-to-end application scenarios and verify that the overall system behaves as expected.

> **Note:** The descriptions above explain the purpose of each workbook based on its filename and repository organisation. Refer to the individual Excel sheets for the exact application, scenarios, test data, and results documented in each workbook.

## Test Case Documentation Format

The test case documents use a structured spreadsheet approach. The standard fields used in this work are:

| Column | Purpose |
|---|---|
| **Sl No.** | Unique serial number for identifying each test case. |
| **Test Case Description** | Describes the condition or scenario being tested, along with the steps to perform it. |
| **Test Case Data** | Contains the input values or data required to execute the test case. |
| **Expected Output** | Specifies the result that should occur when the test steps are performed correctly. |
| **Actual Output** | Records the behaviour or result observed during execution. |
| **Status** | Indicates whether the observed result matches the expected result, such as Pass or Fail. |

### Example of the Documentation Structure

The following is an illustrative example of how a test case can be documented. It is not a claim that this exact scenario appears in one of the workbooks.

| Field | Example |
|---|---|
| Sl No. | 1 |
| Test Case Description | Case: 1 – Verify that a user can enter valid login credentials. Steps: 1. Open the login page. 2. Enter a registered username. 3. Enter the correct password. 4. Click the Login button. |
| Test Case Data | Registered username and valid password |
| Expected Output | The user should be able to log in successfully and should be redirected to the appropriate page. |
| Actual Output | To be filled after execution. |
| Status | To be filled after execution. |

## Testing Concepts Covered

The repository is organised around test case preparation, integration testing, and system testing. The following concepts explain the testing approach relevant to these activities.

### Test Scenario and Test Case

- **Test scenario:** A high-level functionality or condition that needs to be verified.
- **Test case:** A documented set of preconditions, steps, test data, and expected results used to verify a particular condition.

A single test scenario can have multiple test cases to cover different input conditions and user behaviours.

### Positive Testing

Positive testing verifies that the application works correctly when valid inputs and expected user actions are provided.

### Negative Testing

Negative testing checks how the application behaves when invalid, incomplete, or unexpected inputs are provided. It helps verify that errors are handled properly.

### Boundary Value Analysis

Boundary Value Analysis focuses on values at the edges of an allowed input range. For example, if a field accepts values from 1 to 100, the boundary values and values immediately outside the range can be considered for testing.

### Equivalence Partitioning

Equivalence Partitioning divides input data into groups that are expected to behave similarly. Instead of testing every possible value, representative values from valid and invalid groups are selected.

### Integration Testing

Integration testing verifies interactions between connected modules, including data exchange, control flow, and expected responses between components.

### System Testing

System testing validates the complete application as a whole. It focuses on whether the integrated system meets its functional and non-functional requirements.

*These are explanations of relevant testing concepts; consult the workbooks to identify which techniques are explicitly applied in each exercise.*

## Test Case Preparation Workflow

A systematic test case preparation process helps make test documentation consistent and useful.

1. **Understand the functionality:** Identify the feature or behaviour that needs to be tested.
2. **Identify test scenarios:** List the different conditions and user actions that should be verified.
3. **Identify input conditions:** Determine valid, invalid, empty, and boundary inputs where applicable.
4. **Prepare test data:** Select the values required to execute each test case.
5. **Write test steps:** Describe the actions in a clear sequence so that another tester can reproduce the test.
6. **Define expected output:** Specify the correct application behaviour before execution.
7. **Execute the test case:** Perform the documented steps on the application under test.
8. **Record actual output:** Write down the result observed during execution.
9. **Update status:** Mark the test case as Pass or Fail based on the comparison between expected and actual results.
10. **Review the documentation:** Check that the test case is understandable, complete, and not unnecessarily duplicated.

## Test Case Execution and Result Recording

During execution, the expected output is compared with the actual application behaviour.

- **Pass:** The actual result matches the expected result.
- **Fail:** The actual result does not match the expected result.
- **Not Executed:** The test case has not yet been performed.

When a test case fails, the observed behaviour should be recorded clearly so that the issue can be investigated. A failed test case should not be marked as passed simply because the steps were completed.

The actual output and status should be updated based on execution rather than assumed in advance.

## Tools and Technologies

| Tool / Technology | Usage |
|---|---|
| **Microsoft Excel** | Preparing and maintaining test case documentation in workbook format. |
| **Google Sheets** | An alternative spreadsheet application for viewing or editing `.xlsx` files. |
| **Manual Software Testing** | Performing test steps and comparing actual behaviour with expected results. |
| **Git** | Tracking changes to the project files. |
| **GitHub** | Hosting and maintaining the test case documentation repository. |

## How to Use This Repository

### Option 1: Download the Repository

1. Open the [Testcases_report repository](https://github.com/kushalsgowda19/Testcases_report).
2. Select **Code**.
3. Choose **Download ZIP**.
4. Extract the downloaded ZIP file.
5. Open the required `.xlsx` workbook using Microsoft Excel or Google Sheets.

### Option 2: Clone the Repository

Make sure Git is installed, then run:

```bash
git clone git@github.com:kushalsgowda19/Testcases_report.git
```

Move into the repository folder:

```bash
cd Testcases_report
```

Open the required Excel workbook using a spreadsheet application.

### Reviewing a Test Case

1. Open the relevant workbook.
2. Review the test case description and steps.
3. Check the test data and expected output.
4. If executing the test, perform the steps on the application under test.
5. Enter the observed result in the Actual Output column.
6. Update the Status column according to the result.

## Learning Outcomes

Through preparing and organising these test case documents, the project supports practical learning in:

- Writing structured and understandable test cases.
- Breaking application functionality into testable scenarios.
- Selecting relevant test data for test execution.
- Defining expected results clearly.
- Understanding positive and negative test conditions.
- Recognising the purpose of integration testing and system testing.
- Comparing actual application behaviour against expected behaviour.
- Recording test execution results in a consistent format.
- Maintaining testing documents using Excel and GitHub.

## Scope and Limitations

- This repository focuses on **manual test case documentation**.
- The deliverables are Excel workbooks (`.xlsx`).
- The repository does not contain application source code.
- No automated test scripts or automation framework are included.
- Test execution results should be interpreted from the entries in the respective workbooks.
- The repository does not claim performance, security, or compatibility testing unless those activities are explicitly documented in the workbooks.

## Author

**Kushal S**

- GitHub: [@kushalsgowda19](https://github.com/kushalsgowda19)
- Repository: [Testcases_report](https://github.com/kushalsgowda19/Testcases_report)

---

If you find this repository useful for learning manual software testing, feel free to explore the Excel workbooks and use them as a reference for understanding test case documentation.
