# Customer support triage

A vendor-neutral WhatsApp CRM pattern. Use approved templates where required; do not collect passwords, payment card details or access tokens.

```mermaid
flowchart TD
 A[Incoming request] --> B[Identify issue and order reference]
 B --> C{Urgent or sensitive?}
 C -->|Yes| D[Escalate to human]
 C -->|No| E[Check approved knowledge base]
 E --> F{Resolved?}
 F -->|Yes| G[Confirm and close]
 F -->|No| D
 D --> H[Record owner and next step]
```

## Example opening
Hello! To help with your request, could you share your order reference and briefly describe what happened? Please do not send passwords or payment card information.

## CRM fields
Ticket ID, category, priority, assigned owner, status, consent or contact basis, next action. Retain only data needed for support.

## Quality checks
Avoid promising unverified deadlines; acknowledge receipt; escalate disputes, financial requests and account-security concerns. Record resolution and allow the customer to reopen.
