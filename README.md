# SQL Injection Vulnerability Detection Tool

## Project Overview
This project is a Python-based security testing tool designed to identify potential SQL Injection vulnerabilities in web applications.  
It works by sending safe test payloads to URL parameters and analyzing server responses for common SQL error patterns.

The tool is intended for **educational and ethical security testing purposes only**.

---

## Objectives
- Detect potential SQL Injection vulnerabilities
- Analyze how web applications handle malicious input
- Identify insecure input validation
- Assist developers in improving application security

---

## Features
- Accepts target URL with parameters
- Automatically extracts query parameters
- Injects controlled SQL test payloads
- Detects SQL error messages in responses
- Classifies target as VULNERABLE or NOT_VULNERABLE
- Logs scan results to a CSV file

---

## Technologies Used
- Python 3
- requests
- urllib.parse
- re
- time
- csv

---

## How the System Works
1. User provides a target URL containing query parameters
2. The tool extracts URL parameters
3. Predefined SQL test payloads are injected into parameters
4. HTTP requests are sent to the target
5. Server responses are analyzed
6. SQL error patterns are searched in responses
7. Vulnerability status is determined
8. Results are displayed and logged

---

## Detection Logic
- If the server returns SQL-related error messages after payload injection, the parameter is marked as vulnerable
- If no SQL error patterns are found, the parameter is considered safe
- The final result is based on cumulative analysis of all tested parameters

---

## Scan Configuration
- Payloads tested per parameter: 5
- Request timeout: 5 seconds
- Delay between requests: 0.5 seconds
- Average scan duration: 5–10 seconds per URL

---

## Input Format
Example:
