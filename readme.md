cat > README.md << 'EOF'
# 🚀 Jira API Testing Suite - AST Assignment

<div align="center">

![Jira API Testing](https://img.shields.io/badge/Jira-API_Testing-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

**Automated Software Testing (SESD3263) - Assignment 1**

</div>

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Team Members](#-team-members)
- [API Endpoints Tested](#-api-endpoints-tested)
- [HTTP Methods Covered](#-http-methods-covered)
- [Technologies Used](#-technologies-used)
- [Setup Instructions](#-setup-instructions)
- [Test Cases](#-test-cases)
- [Variables Management](#-variables-management)
- [Authentication](#-authentication)
- [Running the Tests](#-running-the-tests)
- [Project Structure](#-project-structure)
- [Screenshots](#-screenshots)
- [License](#-license)

---

## 📖 Overview

This project contains comprehensive **API testing** for **Jira Software Cloud REST API v3** as part of the Automated Software Testing course assignment. The test suite covers CRUD operations on Jira projects with proper authentication, parameterization, and response validation.

### 🎯 Key Features
- ✅ **8 API endpoints** tested covering all HTTP methods
- ✅ **Basic Authentication** implementation
- ✅ **Collection & Global Variables** for reusability
- ✅ **Path & Query Parameters** usage
- ✅ **Test Scripts** with status code and response validation
- ✅ **Team collaboration** via Postman workspace

---

## 👥 Team Members

| Name | Registration Number | Role |
|------|-------------------|------|
| **Nabeel Ijaz** | L1F22BSSE0286 | API Testing, Documentation |
| **Intisar Amjad** | L1S23BSSE0058 | Test Scripts, Validation |
| **Mutiullah** | L1F22BSSE0280 | Environment Setup, Reporting |

---

## 🔗 API Endpoints Tested

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/rest/api/3/project` | Get all projects |
| GET | `/rest/api/3/project/search` | Search/recent projects |
| GET | `/rest/api/3/myself` | Get current user info |
| GET | `/rest/api/3/project/{key}` | Get project by ID/Key |
| POST | `/rest/api/3/project` | Create new project |
| PUT | `/rest/api/3/project/{key}` | Update project details |
| DELETE | `/rest/api/3/project/{key}` | Delete project |

---

## 📡 HTTP Methods Covered

| Method | Count | Endpoints |
|--------|-------|-----------|
| **GET** | 5 | Get projects, search, user info, by ID, with params |
| **POST** | 1 | Create project |
| **PUT** | 1 | Update project |
| **DELETE** | 1 | Delete project |

✅ **Total: 8 Requests** (exceeds requirement of 5)

---

## 🛠️ Technologies Used
┌─────────────────────────────────────────────────────────┐
│ 🔧 Postman - API testing platform │
│ 🌐 Jira REST API v3 - Target system under test │
│ 🔐 Basic Auth - Authentication mechanism │
│ 📦 Git & GitHub - Version control │
│ 🤖 GitHub Actions - CI/CD automation (optional) │
└─────────────────────────────────────────────────────────┘

text

---

## 🚀 Setup Instructions

### Prerequisites
- [Postman](https://www.postman.com/downloads/) installed
- Jira account with API access
- API token from [Atlassian](https://id.atlassian.com/manage-profile/security/api-tokens)

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-username/jira-api-testing.git
cd jira-api-testing
Step 2: Import to Postman
Open Postman

Click Import → Upload Files

Select postman-collection/API-Testing-Assignment.json

Click Import

Step 3: Set Up Environment
Click Environments → Import

Import example-environment.json

Rename to Jira-Production

Fill in your credentials:

Variable	Your Value
basic_url	https://your-domain.atlassian.net
jira_token	Your API token
Username_jira	Your email
Step 4: Run Tests
Select the environment from dropdown

Click on collection → Run

Click Run Jira API Tests

🧪 Test Cases
1. GET All Projects

2. POST Create Project

3. GET User Info (GetID)

4. GET Recent Projects

5. GET Project by ID/Key (Path Parameter)

6. PUT Update Project

7. DELETE Project

8. GET with Query Parameters

📊 Variables Management
Collection Variables
Variable	Value	Purpose
basic_url	https://your_domain.atlassian.net/	Base Jira URL
Global Variables
Variable	Value	Purpose
Username_jira	User email	Authentication
maxResult	maxResults	Query param key
StartAt	startAt	Pagination param
Variable Usage Examples
json
// Using collection variable
"url": "{{basic_url}}/rest/api/3/project"

// Using global variables in query params
"url": "{{basic_url}}/search?{{maxResult}}=10&{{startAt}}=2"

🔐 Authentication
Method: Basic Authentication

Implementation
http
Authorization: Basic {{base64_encoded_credentials}}
Where credentials = {{Username_jira}}:{{jira_token}}

