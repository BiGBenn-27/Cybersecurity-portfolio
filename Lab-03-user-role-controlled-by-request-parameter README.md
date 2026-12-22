# Lab 03 - User Role Controlled by Request Parameter

Platform: PortSwigger Web Security Academy
Category: Access Control Vulnerability
Tools Used: Burp Suite Community Edition, Web Browser
Author: Benjamin Danquah
Date: December 2026

## 1. Objective

The objective of this lab was to determine whether a standard user could escalate their privileges to administrator level by modifying a request parameter, and to document the forensic evidence of the attack.

## 2. Lab Setup

- Logged in as a standard user: wiener
- Target application: PortSwigger Web Security Academy lab environment
- Proxy: Burp Suite with Intercept enabled

## 3. Observation

When updating my email address on the /my-account page, Burp Suite captured the following POST request:

POST /my-account/change-email
roleid=1
email=wiener@normal-user.net

Analysis:
- roleid=1 represents a standard user
- roleid=2 represents an administrator

The vulnerability exists because the server trusted the roleid value supplied by the client, rather than verifying the user's role from the server-side session.

## 4. Exploitation Steps

1. Logged in as the standard user wiener
2. Enabled Intercept in Burp Suite
3. Navigated to My Account and attempted to update the email address
4. Intercepted the POST request to /my-account/change-email
5. Changed the parameter from roleid=1 to roleid=2
6. Switched to the Raw view and updated the Content-Length header to reflect the new body length, otherwise the request would fail
7. Forwarded the modified request
8. Refreshed /my-account — the Admin Panel link became visible
9. Accessed the Admin Panel and deleted the user carlos to complete the lab

## 5. Forensic Evidence
- **Before:** Standard dashboard, no Admin Panel
- **Intercepted Request:** roleid=1 changed to roleid=2
- **After:** Admin Panel visible, admin privileges granted
- **Artifacts Preserved:** Burp Suite Proxy History, HTTP requests, Before/After screenshots in /screenshots/
- **Forensic Note:** In a real case, this attack would leave traces in server logs, session cookies, and database logs — enough for an investigator to reconstruct the full attack timeline and link it to user wiener.


## 6. Impact

If this vulnerability existed in a production application:
- Any authenticated attacker could escalate to administrator
- An attacker could delete users, access sensitive data, and compromise the entire application
- This could lead to full administrative takeover

## 7. Remediation

- Never trust role values supplied by the client
- Store user roles exclusively in the server-side session
- Enforce authorization checks on every administrative endpoint
- Implement strict server-side access control, rather than relying on hidden or client-side parameters

## 8. Lesson Learned

Client-side parameters are not a security control. If the server does not independently verify them, an attacker can modify them.

This lab was conducted in an isolated, legal lab environment for educational and defensive security purposes.

---
