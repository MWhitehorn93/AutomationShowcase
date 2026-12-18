# AutomationShowcase  
### Professional Portfolio by **Matthew Whitehorn**

Welcome to my Automation Showcase — a curated collection of real-world automation examples designed to demonstrate my technical abilities, problem-solving approach, and readiness for roles involving automation, QA engineering, workflow optimization, scripting, or full-stack development.

This repository highlights my hands-on experience building reliable, scalable, and well-tested automation solutions using TypeScript and modern tooling.

---

## About Me

**Matthew Whitehorn**  
Automation Developer | QA Engineer | Software Developer  
whitehornmatthew@gmail.com  

I specialize in designing and building automated testing and workflow systems that improve software reliability and reduce manual effort. My core strengths include end-to-end test automation, framework design, and creating scalable, maintainable QA solutions.

I work primarily with TypeScript, JavaScript, Node.js, and Playwright, with a strong focus on clean architecture, reusable components, and practical engineering patterns used in production environments.

My approach combines software engineering principles with QA discipline to build automation systems that are robust, efficient, and easy to extend.
---

## Core Competencies
Leadership & Collaboration: Team leadership, mentorship, stakeholder communication, cross-functional collaboration, and driving quality initiatives within agile environments
Testing Tools & Frameworks: Cypress, Playwright, Cucumber, Postman, Selenium (familiar), Jest
Programming & Scripting: JavaScript, TypeScript, SQL, C#, Gherkin
DevOps & CI/CD: Azure DevOps, GitHub, Git, AWS, CodeBuild
Project & Issue Management: Jira, Confluence, TestRail, X-Ray
Testing Types: Automation, End-to-End, API, Integration, Regression, Exploratory, Manual, Smoke, Security, Non-functional, FAT, SAT


## Purpose of This Repository

This project is intentionally built as a **technical portfolio** to show:

- My ability to design **clean, maintainable, production-ready automation code**
- Strong skills in **TypeScript**, Node.js, and structured project architecture
- Practical experience writing tests, processing data, and automating workflows
- How I think about **scalability, readability, and real-world constraints**
- My capability to contribute immediately to engineering, QA, or automation teams

---

## What You’ll Find Here

- **Reusable automation scripts** written in TypeScript  
- **Data processing utilities** and transformation workflows  
- **Testing examples** demonstrating how I validate automation logic  
- **Clear project architecture** reflecting real engineering practices  
- A foundation that can be extended to CI pipelines, API workflows, scraping tasks, etc.

---

## AI-Assisted Development

I used GitHub Copilot and ChatGPT to help me along the coding these tests. Following examples is how AI tools helped me. 
1. Syntax, when I needed reminding on a certain Syntax. AI pointed me in the correct direction. 
2. Approach, with the help of AI. I assured that I was using the best approach possible keeping things maintainable and scalable. 
3. Pull Requests, without someone reviewing my code. I enabled AI to carry out my own Pull Requests. 

Along with helping me, I still recognised that the code the tools I used could have been stronger. For example, when I was writing out the API tests. The code was only asserting response code. I recognised that this is not acceptable and ensured I and the AI wrote code which asserted the response body. 
---

## Project Structure
/data         — sample datasets, inputs, and assets used by automation scripts
/pages        — Page Object Model approach to testing
/tests        — test suites 
/config       — configuration files, environment variables
package.json  — Node.js dependencies, scripts, and build/test commands
README.md     — this documentation file
.gitignore    — files and folders to ignore in Git

## Getting Started

### Install Dependencies

```bash
git clone https://github.com/MWhitehorn93/AutomationShowcase.git
cd AutomationShowcase
npm install

```
### Helpful commands

```bash
npx playwright test < script-name > 
you can add --headed on the end of the command if you want to see the test run with the UI
```

