# Personas
| Role      | Name   | Description                                                                                                             |
| Developer | "Marc" | Marc is a developer who develop his application using BDD approach. He wants to store the reports of his E2E test runs for his projects. |

# Use Cases
## Feature: Managing Projects
Projects is the highest group of the reports. Projects are create automatically when the first test run report is uploaded.

**Rule:** Creating Projects

**Scenario:** Creating new project automatically<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**WHEN** Uploading report for 'Bold Ideas' project<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**THEN** 'Bold Ideas' report should be created

**Scenario:** Do not create new project<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**GIVEN** 'Bold Ideas' project has report <br/>
&nbsp;&nbsp;&nbsp;&nbsp;**WHEN** Uploading report for 'Bold Ideas' project<br/>
&nbsp;&nbsp;&nbsp;&nbsp;**THEN** 'Bold Ideas' report should not be created again

