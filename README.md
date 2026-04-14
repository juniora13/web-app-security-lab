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

---

## 📄 `notes/vulnerability-map.md`
```md
# OWASP Mapping

## SQL Injection
- Risk: High
- Impact: Data breach
- Fix: Parameterized queries

## XSS
- Risk: Medium
- Fix: Output encoding

## IDOR
- Risk: High
- Fix: Authorization checks on every request
