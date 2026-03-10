# Technical to GRC Mapping Project

## Overview
This project demonstrates how a technical vulnerability can be translated into Governance, Risk, and Compliance (GRC) concepts. The vulnerability analyzed in this case study is SQL Injection in a login function.

## Vulnerability
SQL Injection is a web application vulnerability that occurs when user input is not properly validated before being used in database queries. Attackers can manipulate SQL queries to bypass authentication or access sensitive data.

## Risk
The main risk is unauthorized access to the application. Attackers may gain access to user or administrator accounts, which can lead to further exploitation of the system.

## Business Impact
If the vulnerability is exploited, the organization may face:

- Exposure of sensitive customer data
- Financial loss
- Legal penalties
- Damage to customer trust
- Reputational damage

## Technical Controls
To prevent SQL Injection, organizations should implement:

- Parameterized queries (prepared statements)
- Input validation and sanitization
- Web Application Firewall (WAF)
- Regular vulnerability scanning and penetration testing

## Policy Controls
Security governance should support these technical controls through:

- Secure Software Development Lifecycle (Secure SDLC)
- Mandatory code reviews
- Secure coding training for developers
- Change management approvals before deployment

## ISO / NIST Mapping
This vulnerability relates to several security control areas including:

- Application security controls
- Vulnerability management
- Access control
- Logging and monitoring

These align with ISO 27001 and NIST cybersecurity framework practices.

## Audit Evidence
To demonstrate compliance and security control implementation, organizations may maintain:

- Secure code review documentation
- Penetration testing reports
- WAF security logs
- Change management approval records

## Control Testing Result
Security testing confirmed that after implementing parameterized queries and proper input validation, the SQL Injection vulnerability was mitigated. WAF logs also show malicious attempts being blocked successfully.

## Purpose
This project shows the ability to connect technical cybersecurity issues with governance, risk management, and compliance frameworks.
