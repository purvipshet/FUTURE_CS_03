# 🔐 API Security Risk Analysis | Future Interns – Task 3

## 📌 Project Overview
This project was completed as part of **Task 3** of the Future Interns Cyber Security Internship.

The objective is to perform a basic REST API security assessment, identify potential security risks, analyze API responses, and recommend security improvements.

## 🎯 Objectives
- Understand REST API request and response behavior.
- Test valid and invalid API endpoints.
- Examine authentication configuration.
- Review API rate-limiting documentation.
- Identify potential security risks.
- Recommend suitable security measures.

## 🛠️ Tools & Technologies
- **Postman** – Sending API requests and analyzing responses.
- **JSONPlaceholder** – Public REST API testing environment.
- **Google Chrome** – API documentation review.
- **HTTP/HTTPS** – Communication protocols.
- **JSON** – Response data format.

## 🔍 API Security Testing

Target API: `https://jsonplaceholder.typicode.com`

| Test Case | Endpoint | Observed Result |
|---|---|---|
| Valid Request | `/users/1` | 200 OK |
| Invalid User ID | `/users/999999` | 404 Not Found |
| Invalid Input | `/users/abc` | 404 Not Found |
| Authentication Check | `/users/1` | No Auth – 200 OK |
| Rate Limiting Check | Official API Guide | Not Verified |

## ⚠️ Key Security Risks Analyzed
- Broken Authentication and Authorization
- Broken Object Level Authorization (BOLA)
- Sensitive Data Exposure
- Improper Input Validation
- Unrestricted Resource Consumption
- Improper Error Handling

*Note: These are potential production API risks. No confirmed vulnerability was established in the JSONPlaceholder demonstration API.*

## 🛡️ Security Recommendations
1. Implement strong authentication using OAuth 2.0 or JWT.
2. Enforce proper authorization and access controls.
3. Validate and sanitize user inputs.
4. Minimize sensitive data exposure.
5. Implement API rate limiting.
6. Enforce HTTPS encryption.
7. Use standardized error responses.
8. Monitor suspicious API activities.

## 📄 Project Report
The complete API Security Risk Analysis Report is available in this repository.

**File:** `API_Security_Risk_Analysis_Report.pdf`

## 🎓 Internship Details
- **Organization:** Future Interns
- **Internship Track:** Cyber Security
- **Task:** Task 3 – Basic REST API Security Assessment
- **Task Code:** FUTURE_CS_03

## 👩‍💻 Author
**Purvi P Shet**  
Department of Information Science and Engineering  
JNNCE, Shivamogga | VTU

---

⭐ *Learning cybersecurity through practical API security assessment and analysis.*
