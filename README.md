<div align="center">

<img src="screenshots/banner.jpg" alt="Slackroid: software and AI studio in Delhi, India" width="100%">

# Slackroid Web

**The website, free online tools and admin panel behind slackroid.com**

[![Website](https://img.shields.io/badge/website-live-0E9F6E)](https://slackroid.com)
[![Backend](https://img.shields.io/badge/backend-PHP%208%20%2B%20MySQL-777BB4?logo=php&logoColor=white)](#tech-stack)
[![Frontend](https://img.shields.io/badge/frontend-vanilla%20JavaScript-F7DF1E?logo=javascript&logoColor=black)](#tech-stack)
[![Free tools](https://img.shields.io/badge/free%20tools-23-8B5CF6)](https://slackroid.com/tools)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

[Website](https://slackroid.com) · [Free tools](https://slackroid.com/tools) · [Our work](https://slackroid.com/portfolio) · [Architecture](ARCHITECTURE.md)

</div>

> **About this repository:** Slackroid Web is a private, commercial project and its source code is proprietary.
> This is a portfolio showcase with a product overview, architecture notes and screenshots.
> **It contains no source code and is not open source.**

---

## The problem

A software studio's website has several jobs: explain its services, show its work, appear in search and handle enquiries. Using a separate product for each job spreads content and leads across different systems.

Small businesses, students and job seekers in India also need quick help with everyday paperwork, such as GST invoices, exam photos within a size limit and UPI QR codes. Many online tools need an upload or an account for this.

## The solution

Slackroid Web brings the company website, a blog, 23 free tools and a custom admin panel into one PHP application. The document and image tools work on files in the visitor's browser, and no tool needs an account.

## Features

### For visitors

| Area | Features |
|---|---|
| Services and work | Service pages, live product pages, and website design pages for local areas |
| Pricing | Plans in INR and USD, with monthly and yearly options |
| Blog | Articles and videos with search and categories |
| Website audit | A request form for a free review by a person, with a separate choice about marketing emails |
| Careers and certificates | Job applications, company certificates and certificate checks |

### Free tools

| Category | Tools | Examples |
|---|---|---|
| PDF and image | 6 | Exam photo and signature resizer, PDF compressor, PDF to JPG |
| GST and business documents | 6 | GST invoices, quotations, salary slips, rent receipts |
| WhatsApp and marketing | 6 | WhatsApp links, digital visiting cards, restaurant QR menus |
| HR, IT and SEO | 5 | ATS resume builder, CCTV storage calculator, domain authority checker |

### For the team

| Area | Features |
|---|---|
| Leads | Automatic scores, enquiry sources, statuses, notes and CSV export |
| Content | Services, projects, blog posts, FAQs, testimonials and other pages |
| Quotations | Create and copy quotations, track their status and make printable PDFs |
| Pricing | Edit the plans shown on the website |
| Team access | Roles with no access, view or edit permission for each section |

## Screenshots

### Website

<table>
<tr>
<td><img src="screenshots/home.jpg" alt="Slackroid home page" width="420"></td>
<td><img src="screenshots/services.jpg" alt="Slackroid services page" width="420"></td>
</tr>
<tr>
<td><img src="screenshots/work.jpg" alt="Products built by Slackroid" width="420"></td>
<td><img src="screenshots/blog.jpg" alt="Slackroid blog with search and categories" width="420"></td>
</tr>
</table>

### Free tools and website audit

<table>
<tr>
<td><img src="screenshots/tools.jpg" alt="Free tools page with search and categories" width="420"></td>
<td><img src="screenshots/audit.jpg" alt="Free website audit request form" width="420"></td>
</tr>
</table>

### On a phone

<table>
<tr>
<td><img src="screenshots/mobile-home.jpg" alt="Slackroid home page on a phone" width="220"></td>
<td><img src="screenshots/mobile-tools.jpg" alt="Free tools on a phone" width="220"></td>
</tr>
</table>

The screenshots show public pages from December 2026. The live website may have changed since then. Admin screens are not shown because they contain private business data.

## Architecture

```mermaid
flowchart LR
  V[Visitor's browser] -->|page request| APP[PHP 8 application]
  V -->|enquiry| API[Form handlers]
  V --> T[Document and image tools<br/>in the browser]
  A[Team member] --> ADM[Admin panel<br/>with roles]
  APP --> DB[(MySQL)]
  API --> DB
  ADM --> DB
```

Read more in **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## Engineering highlights

- **Custom PHP application.** The website and admin panel use PHP and MySQL without an application framework, and run on shared hosting.
- **Files stay on the device.** The PDF and image tools process files in the browser.
- **SEO is part of the application.** It includes page metadata, structured data, an XML sitemap and an `llms.txt` file. Structured data covers content such as services, articles, FAQs and breadcrumbs.
- **Audit requests and marketing consent are separate.** Asking for an audit does not sign someone up for marketing. Consent is recorded separately and can be withdrawn.
- **Analytics needs permission.** Microsoft Clarity loads only if the visitor accepts it, and never on the free tools pages.
- **Permissions are checked on the server.** A role with view access can open a section but cannot change it.
- **Designed for desktop and mobile.** Layouts adapt to the screen size.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | PHP 8, PDO |
| Database | MySQL |
| Frontend | HTML, CSS, vanilla JavaScript |
| Search | JSON-LD, Open Graph, XML sitemap, `llms.txt` |
| Asset minification | esbuild |

## About

Built by **Gaurav Bansal**, founder of [Slackroid](https://slackroid.com), Delhi, India.

[Portfolio](https://gauravbansal.slackroid.com/) · [GitHub](https://github.com/gaurav9968)

Related projects: [Updeshad](https://github.com/gaurav9968/updeshad) · [Slackroid Tools](https://github.com/gaurav9968/slackroid-tools) · [NumStock](https://github.com/gaurav9968/numstock) · [SlackPass](https://github.com/gaurav9968/slackpass) · [Slackroid Marketplace](https://github.com/gaurav9968/slackroid-marketplace) · [Slackway](https://github.com/gaurav9968/slackway)

## License

© 2026 Gaurav Bansal / Slackroid. **All rights reserved.** Published for portfolio and evaluation purposes only. See [LICENSE](LICENSE).

Third-party names and logos belong to their owners.
