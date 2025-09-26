# API Reconnaissance & Request/Response Manipulation

## Introduction

Many applications use a simple "client-side" model for security, where all the logic is in the APK. However, most modern, complex applications use a "client-server" model. In this setup, the app itself is just a dumb terminal, and all sensitive checks (e.g., license verification, content access) are done on a secure backend server. In this scenario, **APK modification is useless**, as the server will simply ignore any changes you make to the app.

To bypass server-side restrictions, you must understand how the app's API works. This process is called **API reconnaissance**.

---

## Core Concepts

* **API Endpoints**: These are the specific URLs that the app communicates with (e.g., `api.example.com/v1/user/login`). Identifying these endpoints is the first step.
* **Request & Response Bodies**: The app sends data to the server in a **request body** (e.g., a username and password in JSON format). The server sends data back in a **response body**. Understanding the structure and content of these bodies is critical.
* **HTTP Headers**: These are key-value pairs that contain important metadata about the request, such as a session token, an API key, or the app's version. The server often uses these headers for authentication and authorization.

---

## The Workflow for Bypassing Server-Side Restrictions

1.  **Intercept Traffic**: Use a proxy tool like **Burp Suite** or **OWASP ZAP** to capture all network traffic from the app.
2.  **Analyze the Flow**: Use the proxy's history and repeater tools to understand the sequence of requests and responses. For example, a common flow might be: `login_request` -> `authentication_token` -> `get_premium_content_request` (with token).
3.  **Identify the Weakness**: Look for logical flaws in the API. This is where the real skill comes in. Common weaknesses include:
    * **Insecure Direct Object Reference (IDOR)**: The app requests content using an ID (`.../user/12345`). Can you change the ID to `12346` to access another user's data?
    * **Lack of Validation**: The server might not re-validate a user's permissions. Can you modify a request body (e.g., changing `is_pro_user: false` to `is_pro_user: true`) and have the server accept it?
4.  **Manipulate and Test**: Use the proxy's repeater to resend requests with your changes. This allows you to test hypotheses and discover if a modification to the request or response is accepted by the server.

---

## Authoritative Resources

* **OWASP Web Security Testing Guide (WSTG)**: The principles for API testing are the same for web and mobile. The OWASP WSTG is the bible for this topic.
    * [API Testing Section on OWASP](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/07-Input_Validation_Testing/04-Testing_for_IDORs)
* **PortSwigger Web Security Academy**: A fantastic, free resource from the creators of Burp Suite. They have labs specifically on API vulnerabilities.
    * [Web Security Academy API Section](https://portswigger.net/web-security/api-testing)
