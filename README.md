# Web Application Security Lab

## Objective
Practice identifying and documenting common web application vulnerabilities based on OWASP Top 10.

## Tools Used
- Burp Suite
- OWASP ZAP
- Browser DevTools

## Vulnerabilities Simulated
- SQL Injection (A03)
- Cross-Site Scripting (A07)
- Broken Access Control (A01)

## Example Test Case

### XSS Test
Payload:
```html
<script>alert('XSS')</script>
