# Lab 02 - Unprotected Admin Functionality with Unpredictable URL

**Vulnerability:** Unprotected Administrative Panel Disclosed via robots.txt
**Severity:** High
**Platform:** PortSwigger Web Security Academy

## 1. Summary
The administrative panel was hidden at an unpredictable URL, `/administrator-panel`. However, the path was disclosed in `robots.txt`, allowing unauthenticated access.

## 2. Discovery
Inspection of `/robots.txt` revealed `Disallow: /administrator-panel`. Direct navigation to that path granted access to the administrative interface without authentication.

## 3. Exploitation
Within the administrative panel, the user account `carlos` was deleted. The lab was marked as solved.

## 4. Impact
Security through obscurity is not effective. Any attacker who inspects `robots.txt` can locate the administrative panel and gain full control of the application.

## 5. Remediation
Remove sensitive paths from `robots.txt` immediately. Enforce authentication and server-side authorisation for all administrative endpoints, regardless of whether the URL is predictable.

## 6. Forensic Evidence
Server logs would record the following sequence from a single IP address:
`GET /robots.txt` followed by `GET /administrator-panel` and `GET /admin/delete?username=carlos`
This sequence indicates reconnaissance followed by exploitation.
