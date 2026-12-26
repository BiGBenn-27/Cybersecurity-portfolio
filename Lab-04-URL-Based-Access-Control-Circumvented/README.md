# URL-Based Access Control Can Be Circumvented - PortSwigger Lab

## Objective
Access the unauthenticated admin panel at `/admin` and delete user `carlos`.

## The Problem
The front-end system blocks external access to `/admin`. If you go to `/admin` directly, you get blocked.

But the back-end app is built on a framework that supports the `X-Original-URL` header.

## The Exploit
Instead of requesting `/admin` directly, I requested `/` (normal page) but I added this header:

X-Original-URL: /admin

The front-end saw `/` so it allowed it. The back-end saw `X-Original-URL: /admin` so it gave me the admin panel.

## Steps
1. Open lab, login as normal user `wiener:peter`
2. Intercept request in Burp Suite
3. Change request to `/` and add header `X-Original-URL: /admin`
4. Forward request - Admin panel opened
5. Click on user `carlos` -> Delete
6. Lab Solved ✅

## Lesson Learned
Front-end blocking is not real security. If back-end trusts headers like `X-Original-URL`, attacker can bypass access control. Always enforce access control on the server-side, not just front-end.

## Tools Used
- Burp Suite
- PortSwigger Web Security Academy
