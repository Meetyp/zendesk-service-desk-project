# Zendesk Service Desk – Ticket Handling & Account Support

A hands-on service desk portfolio project completed using **Zendesk** and **Service Desk Simulator** in a simulated IT environment.

The project demonstrates ticket review and prioritization, incident troubleshooting, user account requests, requester communication, documentation, and basic Zendesk configuration.

## Tools

- **Zendesk:** Reviewed and prioritized tickets, tracked status, added internal notes, sent requester updates, and created a custom **Request Type** dropdown field.
- **Service Desk Simulator:** Investigated a simulated print-server issue and practised user-directory and account tasks.

## Work completed

### 1. Office-wide printer outage — High priority
- Reviewed the impact across multiple floors, including the effect on the Legal team's ability to print contracts.
- Checked the simulated print server, PRINT01, which showed 95% CPU, 90% memory, and 12 of 13 nodes up.
- Restarted PRINT01 and verified that all 13 nodes were up, CPU had fallen to 24%, memory to 54%, and printing was working.
- Documented the actions, updated the requester, and marked the ticket solved.
- The underlying cause was not established during the exercise.

### 2. New-hire account setup — Normal priority
- Created a user account from the supplied HR details.
- Assigned the requested Engineering, VPN-Users, and CodeRepo-Access groups.
- Checked the profile and group memberships, updated the requester, and marked the ticket solved.

### 3. Legal-name and email change — Low priority
- Updated the simulated directory profile's display name and email address.
- Retained the previous email address as an alias.
- Documented the changes, confirmed completion with the requester, and marked the ticket solved.

### 4. Zendesk configuration
- Created a custom **Request Type** dropdown field in Zendesk Admin Center.
- Added options for **New Hire Access Setup** and **Account Update – Legal Name Change** to classify account requests.

## Service desk practices demonstrated

- Ticket review, prioritization, status tracking, and closure
- Incident Management concepts for restoring a disrupted shared service
- Service Request Management concepts for account requests
- Internal notes and requester-facing updates
- Troubleshooting, verification, and escalation awareness
- Basic Zendesk ticket-field configuration

## Project report

See [`Zendesk-Service-Desk-Project-Report.pdf`](Zendesk-Service-Desk-Project-Report.pdf) for the full nine-page report, including screenshots of the ticket queue, simulated server checks, account changes, requester updates, and Zendesk field configuration.

## Scope and disclaimer

This project was completed in a **simulated environment** for practice and portfolio demonstration. It does not represent work performed in a production IT environment. The report distinguishes completed actions from recommended next steps.
