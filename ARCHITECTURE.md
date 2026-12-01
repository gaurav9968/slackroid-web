# Architecture

A high-level overview of Slackroid Web. Source code, security settings and infrastructure details are private.

## Components

| Component | Role |
|---|---|
| Public website | Creates service, product, pricing, blog and company pages on the server |
| Free tools | Helps with documents, images, business tasks, hiring and SEO |
| Form handlers | Check and save enquiries, audit requests and job applications |
| Admin panel | Lets the team manage content, leads, quotations and access |
| Database | Stores website content and business records |

## How a page loads

```mermaid
sequenceDiagram
  participant V as Visitor
  participant R as PHP router
  participant D as MySQL
  V->>R: Requests a page
  R->>D: Loads the content it needs
  D-->>R: Returns the content
  R-->>V: Sends HTML with metadata and structured data
```

The main page content is included in the HTML, so it can be read before JavaScript runs. Some pages use content stored in the application instead of the database.

## How an audit request works

```mermaid
flowchart TD
  A[Visitor requests an audit] --> B[Server checks the form]
  B --> C[Save the request as a lead]
  C --> D{Agreed to marketing emails?}
  D -->|Yes| E[Save a separate consent record]
  D -->|No| F[Save no marketing consent]
  E --> G[Team reviews the website]
  F --> G
```

The audit is reviewed by a person. It does not depend on marketing consent.

## Design decisions

**One application.** The website and admin panel share a database, so the team can update most content without changing code.

**File processing in the browser.** PDF and image files do not need to be sent to the server for processing. Features such as the domain authority checker and shared links work differently and may use the server.

**Separate access for each admin section.** A role can have no access, view access or edit access. The server checks this before opening or changing a section.

**No application framework.** This keeps the application small enough to run on standard PHP hosting.

## Privacy and security

- Admin passwords are stored as hashes.
- Admin forms are protected against cross-site request forgery (CSRF).
- Permission checks happen on the server.
- Marketing consent is recorded separately from audit requests and can be withdrawn.
- Microsoft Clarity is optional and does not load on the free tools pages.

---

© 2026 Gaurav Bansal / Slackroid. All rights reserved. See [LICENSE](LICENSE).
