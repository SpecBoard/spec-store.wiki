# Personas
| Role      | Name   | Description                                                                                                                              |
| --------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Developer | "Marc" | Marc is a developer who develop his application using BDD approach. He wants to store the reports of his E2E test runs for his projects. |

# Use Cases
## Feature - Managing Projects
Projects are the highest group of the reports. Projects are create automatically when the first test run report is uploaded.

**Rule:** Creating Projects
---
**Scenario:** Creating new project automatically<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** Uploading report for 'Bold Ideas' project<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** 'Bold Ideas' project should be created

**Scenario:** Do not create new project<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** 'Bold Ideas' project has report<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** Uploading report for 'Bold Ideas' project<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** 'Bold Ideas' project should not be created again

## Feature - Managing Versions
Versions are assigned to projects. It represents the different versions of the project.

**Rule**: Creating Versions
---
**Scenario:** Creating new version<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** Uploading report for 'Bold Ideas' project with version '1.3.1'<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** Version '1.3.1' should be created for 'Bold Ideas' project

**Scenario:** Do not create new project<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** Report has already been uploaded to 'Bold Ideas' project with version '1.3.1'<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** Uploading report for 'Bold Ideas' project with version '1.3.1'<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** Previous report of the version '1.3.1' of the 'Bold Ideas' project should be replaced

## Feature - Manage Test Results
Allows to upload test results via an API endpoint. It can be used from differenct test pipeline to upload the test reports.
Test reports also can be seen on the client.

**Rule**: Upload Test Report via API
---

**Scenario**: Upload test report<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** Uploading report for 'Bold Ideas' project with version '1.3.1'<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** Test report should be uploaded

**Rule**: Query Test Report
---
**Scenario**: Query Test Reports<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Given** Report has already been uploaded to 'Bold Ideas' project with version '1.3.1'<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**When** 'Mark' is opening test report of 'Bold Ideas' project's version '1.3.1'<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**Then** Test report should be shown
