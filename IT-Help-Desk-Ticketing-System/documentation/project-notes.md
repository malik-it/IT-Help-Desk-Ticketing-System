# Project Notes

Working notes for the IT Help Desk Ticketing System project.

## Scope

A simulated help desk for a small company, built on Jira Service Management. Employees raise requests through the customer portal or by email, which Jira converts into tickets, and technicians can raise tickets on an employee's behalf; IT technicians work them from queues.

## Ticket types

| Type | Definition |
|---|---|
| Incident | A service that worked has stopped or degraded |
| Service Request | A standard request for something new |

## Classification

Tickets are classified by request type (Get IT help, Request a new account, Report a system problem, Report broken hardware, Request new software, Request new hardware, Request admin access, Onboard new employees) and by component (for example Active Directory or HR Services).

## Workflow (incidents)

Open → Work in progress ⇄ Pending → Completed → Closed, with Escalated and Canceled available when needed.

## Priority guide

| Priority | Use when |
|---|---|
| Highest | The whole company or a critical service is affected and there is no workaround |
| High | A department or a key employee cannot work |
| Medium | One user is affected and a workaround exists |
| Low | Minor inconvenience or a standard request |

## Triage checklist

1. Confirm who is affected and how.
2. Decide whether it is an incident or a service request.
3. Confirm the request type and set the component.
4. Set the priority from impact and urgency.
5. Assign the ticket and tell the employee what happens next.

## Resolution note format

Resolutions are recorded as an internal note with two parts:

- **Root Cause:** what was actually wrong
- **Final Resolution:** what was done and how the result was confirmed

## Communication guidelines

- Acknowledge every ticket promptly.
- Use plain language with non-technical users.
- State the next step and when to expect it.
- Confirm the result with the employee before closing.
- Verify identity before resetting passwords or changing access.
