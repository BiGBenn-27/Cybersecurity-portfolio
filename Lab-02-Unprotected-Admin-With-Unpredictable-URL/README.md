# Lab 02 - Unprotected Admin Functionality with Unpredictable URL

**Vulnerability:** Unprotected Administrative Panel at an Unpredictable URL
**Severity:** High
**Platform:** PortSwigger Web Security Academy

## 1. Summary
The administrative panel was hidden at an unpredictable URL. However, the URL was disclosed in the homepage source code, allowing unauthenticated access.

## 2. Discovery
Inspection of the homepage source code (View Page Source) revealed a link to the administrative panel at an unpredictable URL. Direct navigation to that URL granted access without authentication.

## 3. Exploitation
The administrative URL was copied from the source code and pasted into the address bar. Within the administrative panel, the user account `carlos` was deleted. The lab was marked as solved.

## 4. Impact
Security through obscurity is not effective. Any attacker who inspects the page source can locate the administrative panel and gain full control of the application.

## 5. Remediation
Enforce authentication and server-side authorisation for all administrative endpoints, regardless of whether the URL is predictable. Do not disclose administrative URLs in publicly accessible source code.

## 6. Forensic Evidence
Server logs would record the following sequence from a single IP address:
`GET /` followed by `GET /admin-xxxxxx` and `GET /admin/delete?username=carlos`
This sequence indicates reconnaissance in source code followed by exploitation.
