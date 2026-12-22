# Lab 03 - User Role Controlled by Request Parameter

**Lab:** User Role Controlled by Request Parameter
**Platform:** PortSwigger Web Security Academy
**Category:** Access Control / Broken Access Control

## 1. Objective
To exploit a broken access control vulnerability where the user role is controlled by a request parameter, and escalate from a low-privileged user to administrator.

## 2. Steps
1. Logged in as normal user `wiener`.
2. Navigated to `/my-account?id=wiener` - confirmed normal user access.
3. Intercepted the request in Burp Suite.
4. Changed the `roleid` parameter from `1` (user) to `2` (admin).
5. Forwarded the request and refreshed the account page.
6. Admin Panel appeared - privilege escalation successful.
7. Accessed `/admin/delete?username=carlos` - deleted user `carlos`.

## 3. Impact
An attacker can gain full administrative access, delete users, and take over the application without valid admin credentials.

## 4. Remediation
Do not trust role values from the client. Enforce role checks server-side on every request. Use server-side session management and implement proper access control.

## 5. Forensic Evidence
- **Session Cookie:** Unique `session` cookie ties the request to user `wiener`.
- **Proxy History:** Burp history shows timeline: normal access -> modified request -> admin access.
- **Status Code:** `302 Found` after `/admin/delete` proves the delete succeeded.
- **User-Agent:** `Windows / Chrome` fingerprint matches the attacker machine.
- **Target:** URL `/admin/delete?username=carlos` proves intentional targeting.
