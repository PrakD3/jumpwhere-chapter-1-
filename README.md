# Chapter 1 Assessment – HTTP Request Analysis

## Website Chosen

For this assignment, I analyzed the LinkedIn feed page using Chrome Developer Tools.

**Website:** LinkedIn  
**URL:** https://www.linkedin.com/feed/

---

## Request Details

- **Request Method:** GET
- **Status Code:** 200 OK
- **Protocol:** HTTPS

The browser sends a GET request because it is only requesting the webpage from the server. The server processes the request successfully and returns the LinkedIn feed page with a status code of 200, which means the request was successful.

---

## Response Headers

### 1. Cache-Control
**Value:** `no-cache, no-store, no-transform`

This header tells the browser not to store a cached version of the page because LinkedIn's content changes frequently.

### 2. Accept-CH
**Value:** `Sec-CH-Prefers-Color-Scheme`

This allows the website to know whether the user prefers light mode or dark mode so that it can display the correct theme.

### 3. Alt-Svc
**Value:** `h3=":443"; ma=86400`

This tells the browser that the website supports HTTP/3, which can improve loading speed and overall performance.

### 4. CF-Cache-Status
**Value:** `DYNAMIC`

This indicates that the page is generated dynamically rather than being served from a cached copy.

---

## HTTP vs HTTPS

HTTP and HTTPS are both used to transfer data between a browser and a web server.

The main difference is that HTTPS encrypts the data using SSL/TLS, making it much more secure. This protects sensitive information such as passwords, messages, and personal details from being intercepted.

LinkedIn uses HTTPS because it handles user accounts and private information.

---

## Screenshots

The following screenshots have been included as evidence:

- Network tab showing the main reque!(image.png)st
- Headers of the selected request
- Timing information for the request

---

## Conclusion

This exercise helped me understand how a browser communicates with a web server. By using Chrome Developer Tools, I was able to examine the request method, response status, headers, and the importance of HTTPS in securing communication between the client and the server.