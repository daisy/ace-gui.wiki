# Ace++: Your SMART Assistant

A prospectus for software development.

By George, Avneesh, Romain, and Marisa

## Problem Statement

There are currently three main tools to perform accessibility conformance checking of EPUB publications:

- Ace by DAISY provides automatic checking and covers approximately a third of accessibility issues;
- SMART provides a comprehensive checklist of items to be manually evaluated;
- the Accessible Publishing Knowledge Base provides authoritative accessibility success criteria.

Although these tools can be used by anyone, there are not enough people with the expertise to effectively and efficiently use them in conjunction with each other. Software is needed to empower human intelligence by guiding, educating, and streamlining conformance verification.

The DAISY Consortium is considering a software development project to deliver an interactive EPUB evaluation tool that will guide users through the evaluation process and enable them to develop reports for a variety of uses (internal reporting, external reporting, feedback, etc.).

What we need to determine is whether there is enough interest in such a tool to justify its creation and offset its costs. For this reason, we are circulating this prospectus to get feedback and to help us decide if it is a Go or No-Go to develop the tool.

## Proposed Solution

Ace++ is envisioned to be an application that examines an EPUB 3 publication and launches a guided evaluation process of the accessibility based on WCAG success criteria. DAISY has just released Ace by DAISY and SMART, the Simple Manual Accessibility Reporting Tool, which uses Ace's reports to inform its presentation of a guided checklist. Right now, these tools are separate but can work together.

Ace++ would combine the functionality of these two products, plus the Knowledge Base, into one streamlined interactive desktop application. It will guide the user through evaluating the accessibility of an EPUB 3 publication, including both automated and manual steps. The output of Ace++ will be a report that details exactly what items need to be improved for accessibility. It is intended for people who are performing an extensive audit of a single publication, but it can be used to provide feedback to improve production processes. It will also be a wonderful training experience for anybody needing to learn about accessible publications of all kinds.

### The User Interface Envisioned

After browsing for an EPUB, the fileset is analyzed and Ace++ presents the user with a step-by-step view of accessibility success criteria. Alongside the criteria are synchronized parallel views of the rendered document plus the source code. The user is asked to respond to accessibility success criteria by choosing "conforms" or "fails"; in the case of failure, the user may associate a specific location with each issue as well as enter notes. 

The application will include context-sensitive help. This covers how to use the program itself, seamless integration with the Knowledge Base from DAISY, and guidelines for identifying and fixing individual issues.

### What Happens to the Report

The report can be saved at any point and continued. Once completed, the report can be provided to the author or the production department for improving the content and the workflow process. Links are provided in the report to go to the exact location identified as needing work.

## Target Market and Users 

### Markets

We envision the following markets as requiring a tool like Ace++ to verify accessibility conformance of published content:

* Commercial publishers
* Independent publishers
* Self-publishers
* Third-party certifiers
* Accessibility consultants
* Course and curriculum designers
  * Open Educational Resource (OER) developers
* Institutional document designers

### Accessibility Training and Awareness

Because it offers a step-by-step, guided approach to accessibility conformance, Ace++ will be an excellent training tool. By providing sample EPUB 3 titles with the most common errors, Ace++ will be well-suited for use in workshops and training programs. 

## Questions for You

* Do you think this tool is needed in the digital publishing industry?
* How would you use it in your organization?
* Outside your organization, how else would you see it being used?
* Would you buy it?
* How much would you pay?