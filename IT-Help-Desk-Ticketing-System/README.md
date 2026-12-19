# IT Help Desk Ticketing System – Jira Service Management

A simulated IT Help Desk for a fictional company, **TechCorp**, built on **Jira Service Management**. The project models how a small company's IT support team receives, classifies, prioritizes, assigns, tracks and resolves employee technical issues and service requests through a centralized ticketing system.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Project Objectives](#2-project-objectives)
3. [Technologies and Tools](#3-technologies-and-tools)
4. [Project Environment](#4-project-environment)
5. [Ticket Categories](#5-ticket-categories)
6. [Ticket Management Workflow](#6-ticket-management-workflow)
7. [Priority Levels](#7-priority-levels)
8. [SLA Management](#8-sla-management)
9. [Practical Scenarios](#9-practical-scenarios)
10. [Project Screenshots](#10-project-screenshots)
11. [Skills Demonstrated](#11-skills-demonstrated)
12. [Project Structure](#12-project-structure)
13. [Future Improvements](#13-future-improvements)
14. [Conclusion](#14-conclusion)

---

## 1. Project Overview

An IT Help Desk is the first point of contact for employees who have a technical problem or need something from IT. Without a ticketing system, requests arrive by phone, chat and hallway conversations, and are easily lost, duplicated or handled in the wrong order.

This project uses Jira Service Management to centralize those requests. Employees submit requests through a customer portal or by email, which Jira converts into tickets automatically, and technicians can also raise tickets on an employee's behalf. IT technicians then work them from queues: classifying each ticket, setting its priority, assigning it, troubleshooting, documenting the resolution and closing it.

The environment is simulated and was built to practice IT Service Management (ITSM) fundamentals and day-to-day help desk operations.

---

## 2. Project Objectives

- Understand how a real-world IT Help Desk operates.
- Practice IT Service Management (ITSM) fundamentals.
- Manage incidents and service requests as separate ticket types.
- Organize and prioritize support tickets.
- Simulate communication between employees and IT technicians.
- Understand ticket lifecycle management from creation to closure.
- Practice SLA management and service delivery.

---

## 3. Technologies and Tools

| Area | Description |
|---|---|
| **Jira Service Management** | Ticketing platform: customer portal, email requests, queues, workflow, SLAs |
| **IT Service Management (ITSM)** | Framework of practices for delivering IT as a service |
| **Incident Management** | Restoring normal service when something breaks |
| **Service Request Management** | Handling standard requests such as accounts and software |
| **SLA Management** | Response and resolution targets tracked per ticket |
| **Ticket Workflow Management** | Statuses and transitions each ticket follows |

---

## 4. Project Environment

The project represents the IT support department of a small company.

| Role | Responsibility |
|---|---|
| **Employees** | Report technical issues and service requests through the customer portal or by email, which Jira turns into tickets |
| **IT Help Desk technicians** | Review, classify, prioritize, assign, troubleshoot and resolve tickets, and raise tickets on behalf of employees when needed |
| **Ticket platform** | Jira Service Management, the single place where all requests are recorded and tracked |

Requests are organized by **request type** (the kind of problem or request) and **priority** (how urgent it is), described in the sections below.

---

## 5. Ticket Categories

Tickets are classified by **request type**, which employees choose in the customer portal, and by **component**, which tags the service area affected.

### Request types

The portal groups its request types by area:

| Portal group | Request types |
|---|---|
| **Common Requests** | Get IT help, Request a new account, Report a system problem, Report broken hardware |
| **Computers** | Get IT help, Request new software, Request new hardware, Report broken hardware |
| **Logins and Accounts** | Request admin access, Request a new account, Onboard new employees |
| **Applications** | Request new software, Report a system problem |
| **Servers and Infrastructure** | Report a system problem, Report broken hardware |

### Components

Components identify the service area a ticket relates to, for example Active Directory, Cloud Storage Services, Data Center Services, Email and Collaboration Services, Financial Services, HR Services and Intranet.

### Incidents and service requests

An incident is something that used to work and no longer does; a service request is a standard request for something new. Typical tickets in the project include network and internet access, forgotten passwords, a printer that does not respond, a workstation that fails to power on, software installation, new employee accounts and suspicious email.

---

## 6. Ticket Management Workflow

Incidents follow the project's Incident Management workflow:

```mermaid
flowchart LR
    A[Open] --> B[Work in progress]
    A --> C[Pending]
    B <--> C
    B <--> D[Completed]
    D --> E[Closed]
    A --> F[Canceled]
    C --> F
    F --> E
    B --> G[Escalated]
    C --> G
```

| Status | Meaning |
|---|---|
| **Open** | The ticket has been received and is waiting to be worked |
| **Work in progress** | A technician is investigating or fixing the issue |
| **Pending** | Work is waiting on the employee or another party |
| **Escalated** | The ticket has been handed to a specialist team the first line cannot cover |
| **Completed** | A fix has been applied and documented |
| **Canceled** | The request is no longer needed or was raised in error |
| **Closed** | The ticket is finished |

Service requests use their own statuses, such as *Waiting for support* and *Resolved*.

| Stage | What happens |
|---|---|
| **Ticket creation** | A request arrives through the customer portal or by email, or a technician raises it on the employee's behalf; the summary, description and reporter are recorded |
| **Issue classification** | The technician reviews the ticket, confirms the type (incident or service request), the request type and the component |
| **Priority assignment** | Priority is set from the business impact and urgency |
| **Technician assignment** | The ticket is assigned to a technician, who starts work and moves it to *Work in progress* |
| **Investigation and troubleshooting** | The technician gathers details, reproduces the problem, tests solutions and keeps the employee informed through comments. If the next step depends on the employee, the ticket moves to *Pending*; if it needs another team, it is *Escalated* |
| **Resolution documentation** | The technician records the root cause and the final resolution in an internal note, then moves the ticket to *Completed* |
| **Ticket closure** | The ticket is *Closed* once the issue is confirmed solved; the *Time to close after resolution* SLA tracks this step |

---

## 7. Priority Levels

| Priority | Meaning | Examples |
|---|---|---|
| **Highest** | Company-wide outage or a critical service is down; no workaround | Entire office has no network, email unavailable to everyone |
| **High** | A department or a key employee cannot work | Finance team cannot open the accounting application, a manager's laptop will not boot before a presentation |
| **Medium** | One user is affected and has a workaround | One employee's printer is offline but another printer is available |
| **Low** | Minor inconvenience or a standard request | Software installation request, cosmetic issue, how-to question |

---

## 8. SLA Management

A **Service Level Agreement (SLA)** is a set of time targets for how quickly a support team responds to and resolves tickets. In Jira Service Management, SLAs are measured per ticket and display the time remaining or overdue, helping technicians and supervisors spot tickets at risk and keep service consistent.

The project defines three SLAs, with goals that depend on the ticket category (incident or service request) and priority. Goals are measured against the 9-5 working calendar, and Jira applies the first goal that matches a ticket.

### Time to first response

| Priority | Incidents | Service requests |
|---|---|---|
| Highest | 2h | 4h |
| High | 4h | 8h |
| Medium | 6h | 12h |
| Low | 8h | 16h |
| Other priorities | 12h | 20h |

### Time to resolution

| Priority | Incidents | Service requests |
|---|---|---|
| Highest | 12h | 24h |
| High | 24h | 36h |
| Medium | 36h | 48h |
| Low | 48h | 60h |
| Other priorities | 60h | 72h |

### Time to close after resolution

Applies to both incidents and service requests.

| Priority | Target |
|---|---|
| Highest | 24h |
| High | 48h |
| Medium | 60h |
| Low and other priorities | 72h |

---

## 9. Practical Scenarios

The scenarios below are simulated support cases written to practice classification, prioritization, troubleshooting and documentation.

### Scenario 1 – Employee unable to connect to the company network

| | |
|---|---|
| **Issue description** | An employee reports that the computer shows "No Internet" and cannot reach company resources |
| **Classification** | Incident – network access |
| **Priority** | High (the employee cannot work without access); Medium if a workaround exists |
| **Troubleshooting approach** | Check the cable or Wi-Fi connection; run `ipconfig /all` to look for a valid IP address (an address starting with 169.254 indicates no DHCP response); test the default gateway with `ping`; test name resolution with `nslookup`; renew the address with `ipconfig /release` and `ipconfig /renew`; check the switch port or access point; escalate if other users are affected |
| **Resolution documentation** | Record the symptom, the tests run and their results, the root cause (for example a disconnected cable or an expired lease), the fix applied, and the confirmation from the employee |
| **Jira ticket** | Documented as TEC-7 (see the Resolved Ticket screenshot) |

### Scenario 2 – Employee experiencing Windows login issues

| | |
|---|---|
| **Issue description** | An employee cannot sign in to their Windows account and receives an incorrect-password message |
| **Classification** | Account and login |
| **Priority** | High if the employee cannot work at all; Medium otherwise |
| **Troubleshooting approach** | Verify the employee's identity; check for Caps Lock and keyboard language; check whether the account is locked or expired; reset the password and require a change at next sign-in; confirm the computer can reach the domain if the account is a domain account |
| **Resolution documentation** | Record how identity was verified, the cause (for example a locked account after repeated attempts), the action taken, and that the employee signed in successfully |
| **Jira ticket** | TEC-13 |

### Scenario 3 – Printer not responding

| | |
|---|---|
| **Issue description** | Print jobs stay in the queue and the printer shows as offline |
| **Classification** | Incident – printer |
| **Priority** | Medium; Low if another printer is available |
| **Troubleshooting approach** | Check power, paper and cable or network connection; clear the print queue; restart the Print Spooler service; confirm the printer's IP address and port settings; reinstall or update the driver; print a test page |
| **Resolution documentation** | Record the printer model and location, the cause (for example a stuck job or a wrong port), the fix, and the result of the test page |
| **Jira ticket** | TEC-10 |

### Scenario 4 – Software installation request

| | |
|---|---|
| **Issue description** | An employee asks for a specific application to be installed on their workstation |
| **Classification** | Service request – software installation |
| **Priority** | Low |
| **Troubleshooting approach** | Confirm the business need and obtain manager approval; check license availability and compatibility with the operating system; install the software; verify that it launches and works; inform the employee |
| **Resolution documentation** | Record the approval, the software and version, the license used, the installation date, and the employee's confirmation |
| **Jira ticket** | TEC-17 |

### Scenario 5 – Employee requesting a new user account

| | |
|---|---|
| **Issue description** | A manager requests an account for a new employee starting next week |
| **Classification** | Service request – new user account (component: Active Directory) |
| **Priority** | Low (a standard request with a start date several days away) |
| **Troubleshooting approach** | Confirm the request with the manager; collect the employee's name, department and role; create the account in the appropriate department group; assign access based on role; set a temporary password that must be changed at first sign-in; verify the account works; send the details to the manager securely |
| **Resolution documentation** | Record the requester and approval, the account created, the groups assigned, the date completed, and the confirmation from the manager |
| **Jira ticket** | TEC-18 |

---

## 10. Project Screenshots

### Service Space Dashboard

![Dashboard](screenshots/dashboard.png)

*The space summary with work item status, priority, request type and team workload charts.*

### Customer Request Portal

![Customer Request Portal](screenshots/request-portal.png)

*The TechCorp portal where requests are raised, with request types grouped by area.*

### Email Channel

![Email Channel](screenshots/email-channel.png)

*The email channel that turns customer emails into requests in the service space.*

### Ticket Creation

![Ticket Creation](screenshots/ticket-creation.png)

*The "Get IT help" form, filled in with a summary and description.*

### Ticket Details

![Ticket Details](screenshots/ticket-details.png)

*A ticket with its description, reporter, assignee, status and SLA timers.*

### Ticket Classification

![Ticket Classification](screenshots/ticket-classification.png)

*A service request with its priority and a component selected from the available service areas.*

### Priority and Assignment

![Priority and Assignment](screenshots/priority-and-assignment.png)

*All work listing the priority, assignee, status and resolution of each ticket.*

### Ticket Workflow

![Ticket Workflow](screenshots/workflow.png)

*The Incident Management workflow: Open, Work in progress, Pending, Escalated, Completed, Canceled and Closed.*

### SLA Configuration

![SLA Configuration](screenshots/sla-configuration.png)

*The three SLAs defined for the space.*

![Time to first response](screenshots/sla-first-response.png)

*Time to first response goals by ticket category and priority.*

![Time to resolution](screenshots/sla-resolution.png)

*Time to resolution goals by ticket category and priority.*

![Time to close after resolution](screenshots/sla-close-after-resolution.png)

*Time to close after resolution goals by priority.*

### Queue Management

![Queue Management](screenshots/queue-management.png)

*The all-items queue listing tickets with reporter, assignee and status.*

### Resolved Ticket

![Resolved Ticket](screenshots/resolved-ticket.png)

*A completed incident with its SLA results and the root cause and final resolution documented.*

---

## 11. Skills Demonstrated

| Area | Skills |
|---|---|
| **Help desk operations** | IT Help Desk operations, ticket management, queue handling |
| **Classification** | Incident classification, separating incidents from service requests, prioritization |
| **Technical** | Troubleshooting methodology, problem analysis for network, account, printer and software issues |
| **Service management** | ITSM fundamentals, SLA awareness, workflow management |
| **Professional** | Technical documentation, customer support and communication |

---

## 12. Project Structure

```text
IT-Help-Desk-Ticketing-System/
│
├── README.md
│
├── screenshots/
│   ├── dashboard.png
│   ├── request-portal.png
│   ├── email-channel.png
│   ├── ticket-creation.png
│   ├── ticket-details.png
│   ├── ticket-classification.png
│   ├── priority-and-assignment.png
│   ├── workflow.png
│   ├── sla-configuration.png
│   ├── sla-first-response.png
│   ├── sla-resolution.png
│   ├── sla-close-after-resolution.png
│   ├── queue-management.png
│   └── resolved-ticket.png
│
└── documentation/
    └── project-notes.md
```

---

## 13. Future Improvements

Planned next steps:

- Automation rules for assignment, escalation and status changes
- Email notifications for ticket updates
- Knowledge base articles for recurring issues
- Advanced reporting and dashboards
- Additional request types
- More detailed SLA policies, including custom business-hours calendars and pause conditions

---

## 14. Conclusion

This project provided hands-on practice with the core of IT Help Desk work: receiving requests in a consistent format, classifying and prioritizing them, assigning ownership, documenting resolutions and tracking response times. It also helped connect ITSM concepts such as incident and request management, workflows and SLAs to a working ticketing platform. The same principles apply to any ticketing tool, and the project serves as a base for further work on automation, reporting and knowledge management.
