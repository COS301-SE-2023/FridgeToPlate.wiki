# FridgeToPlate Software Testing Policy

## Table of Contents
1. **Introduction**
2. **Purpose**
3. **Scope**
4. **Policy Statements**
    - 4.1 **Testing Objectives**
    - 4.2 **Responsibilities**
    - 4.3 **Test Environment**
    - 4.4 **Testing Process**
    - 4.5 **Types of Testing**
    - 4.6 **Defect Management**
    - 4.7 **Documentation**
    - 4.8 **Continuous Improvement**
5. **Compliance**
6. **Review and Revision**

## 1. Introduction

This Software Testing Policy outlines the quality assurance and testing procedures for "FridgeToPlate," our software product developed as part of our final year computer science capstone project at Spice Girls Inc. It is designed to ensure the successful development and testing of FridgeToPlate, reflecting industry-standard practices and methodologies.

## 2. Purpose

The purpose of this policy is to:

- Define the objectives and scope of software testing for the FridgeToPlate project.
- Clarify the roles and responsibilities of team members involved in testing.
- Describe the testing process and methodologies to be employed for FridgeToPlate.
- Identify the types of testing to be conducted.
- Define defect management procedures specific to FridgeToPlate.
- Specify the requirements for the FridgeToPlate test environment.
- Establish documentation standards tailored to FridgeToPlate.
- Promote continuous improvement in our software testing practices for FridgeToPlate.

## 3. Scope

This policy applies exclusively to the development and testing of "FridgeToPlate," our final year computer science capstone project at Spice Girls Inc. It covers all stages of the project, including design, development, testing, and documentation.

## 4. Policy Statements

### 4.1 Testing Objectives

Our testing objectives for FridgeToPlate are as follows:

- To verify that FridgeToPlate functions as specified in the project requirements.
- To identify and report defects promptly, ensuring the reliability and user-friendliness of FridgeToPlate.
- To ensure the software meets high-quality standards, enhancing the user experience.
- To validate that FridgeToPlate meets the goals and objectives of our client.

### 4.2 Responsibilities

- **Development Team**: Develop FridgeToPlate in accordance with the project requirements and coding standards.
- **Testing Team**: Plan, design, and execute tests to verify FridgeToPlate's functionality and reliability.
- **Project Lead**: Oversee the testing process and allocate resources effectively.
- **Team Members**: Collaborate on test cases, provide feedback, and assist in defect reporting for FridgeToPlate.

### 4.3 Test Environment

We maintain a dedicated test environment for "FridgeToPlate" that meticulously mirrors the production environment as closely as possible. This ensures that our testing efforts are accurate, reliable, and aligned with real-world conditions.

#### GitHub Actions Jobs

- **GitHub Actions Jobs**: We use GitHub Actions to automate and streamline our Continuous Integration and Continuous Deployment (CI/CD) processes. These jobs are instrumental in running automated tests, validating code changes, and preparing our software for deployment. You can view our GitHub Actions Jobs [here](https://github.com/COS301-SE-2023/FridgeToPlate/actions).

![GitHub Actions Jobs](https://github.com/COS301-SE-2023/FridgeToPlate/assets/102551253/a46efa9b-843d-4c50-9ad6-7624a92bff27)

#### CI/CD Workflows

- **CI/CD Workflows**: Our CI/CD workflows ensure that code changes are thoroughly tested and integrated seamlessly. These workflows encompass unit testing, integration testing, and deployment processes. Snapshots of some of our running CI/CD workflows can be viewed below.

![CI/CD Workflows](https://github.com/COS301-SE-2023/FridgeToPlate/assets/102551253/35edc19e-cd71-4817-927f-805ea4371292)

![Running Workflows](https://github.com/COS301-SE-2023/FridgeToPlate/assets/102551253/c81fd52d-57df-44a4-9bf5-84cd4f3d9621)

Our test environment, coupled with GitHub Actions, enables us to maintain a robust and efficient testing and deployment process for FridgeToPlate, ensuring the reliability and quality of our software.

Please refer to our [GitHub Actions](https://github.com/COS301-SE-2023/FridgeToPlate/actions) for more information.

### 4.4 Testing Process

We follow a structured testing process for FridgeToPlate that includes test planning, test design, test execution, and test reporting. This process will be customized to meet the specific needs of our capstone project and documented accordingly.

### 4.5 Types of Testing

#### Unit Testing

- **Framework**: For unit testing, we employ the [Jest Framework](https://jestjs.io).

  ![Jest Framework](https://github.com/COS301-SE-2023/FridgeToPlate/assets/102551253/7cca7cb6-f2ce-4333-99b7-52d9bebeece2)

- **Test Coverage**: To monitor and assess our unit testing coverage, we utilize the [CodeCov Framework](https://about.codecov.io/). You can view our 
 current test coverage status on [CodeCov](https://app.codecov.io/gh/COS301-SE-2023/FridgeToPlate).

Our unit testing efforts are essential for verifying the correctness and functionality of individual components within our software, ensuring their reliability and robustness.


- End-To-End Testing ([Cypress](https://www.cypress.io)

<img width="424" alt="image" src="https://github.com/COS301-SE-2023/FridgeToPlate/assets/102551253/44a13721-0a46-4e75-a8d0-9639887301b0">
<img width="387" alt="image" src="https://github.com/COS301-SE-2023/FridgeToPlate/assets/102551253/c46882a2-0f15-45cd-a5ec-78f8c4c6b4da">

### 4.6 Deployment

After all tests have passed, the application is then prepared for deployment. We maintain two distinct deployment environments:

- **Production**: The Production environment serves as the live operational platform for our software products. This is where the final, thoroughly tested version of our software is deployed for use by our clients and end-users. The Production environment is meticulously maintained to ensure high availability, stability, and security to minimize any disruptions for end-users.

- **Development**: The Development environment is a dedicated space where software development and testing activities are conducted. It serves as the primary workspace for our Development and Testing teams. Here, new features and enhancements are designed, coded, and tested before being promoted to the Production environment. The Development environment allows for controlled testing and validation without affecting the live system.

Please refer to our [deployment environments](https://github.com/COS301-SE-2023/FridgeToPlate/deployments) for further details.

### 4.7 Defect Management

Defects identified during testing will
e documented, prioritized, and tracked throughout the FridgeToPlate development process. Procedures for defect resolution and retesting will be established.


### 4.8 Documentation

All testing activities for FridgeToPlate, including test plans, test cases, test results, and defect reports, will be documented comprehensively to ensure transparency and accountability.

### 4.9 Continuous Improvement

We will regularly review and improve our testing processes for FridgeToPlate to adapt to project-specific needs and evolving best practices.

## 5. Compliance

All team members involved in software testing for FridgeToPlate are expected to comply with this policy. Non-compliance may impact the success of our capstone project.

## 6. Review and Revision

This policy will be reviewed periodically to ensure its relevance and effectiveness in the context of FridgeToPlate development. Revisions will be made as necessary to reflect changes in project requirements, technology, and industry best practices.
