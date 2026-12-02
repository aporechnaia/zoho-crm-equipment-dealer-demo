<p align="center">
  <img src="assets/banner.png" alt="GreenField Machinery: Zoho CRM sales-to-service demo" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Zoho%20CRM-Enterprise-E42527?logo=zoho&logoColor=white" alt="Zoho CRM Enterprise">
  <img src="https://img.shields.io/badge/Deluge-3%20functions-228B54" alt="Deluge functions">
  <img src="https://img.shields.io/badge/Workflow%20rules-3-0E3B2E" alt="Workflow rules">
  <img src="https://img.shields.io/badge/Data-fictional-A3E635" alt="Fictional data">
</p>

<p align="center">
  <a href="#the-problem">Problem</a> ·
  <a href="#see-it-work">Demo</a> ·
  <a href="#solution-design">Design</a> ·
  <a href="#security-model">Security</a> ·
  <a href="#automation">Automation</a> ·
  <a href="#dashboards">Dashboards</a> ·
  <a href="#how-to-verify">How to verify</a>
</p>

An end-to-end Zoho CRM implementation for a farm machinery dealer that **sells equipment and services it after the sale**. It connects the sales pipeline, the machine inventory and the service desk, so a won deal automatically turns into a sold machine, a warranty and a first maintenance appointment.

> **Demo org, fictional data.** Every company, person, model and serial number is invented. The project was built in a Zoho CRM Enterprise trial to show a typical small-business implementation from requirements to dashboards.

---

## The problem

GreenField Machinery tracks stock, sales and repairs in three separate spreadsheets.

| Pain | What it costs |
|---|---|
| Sales reps don't know which tractors are still available | The same machine gets promised to two customers |
| Technicians see prices and deals | Sensitive commercial data leaks to the field team |
| Urgent breakdowns sit in an inbox | Customers wait during harvest, the worst possible time |
| Nobody books the first service after a sale | Lost service revenue and warranty disputes |

## The result

| Before | After |
|---|---|
| Stock status updated by hand, if at all | A won deal marks the machine **Sold** instantly |
| Warranty dates in someone's head | Warranty end and next service date are set by Deluge |
| First maintenance forgotten | A *Scheduled Maintenance* request is created for +6 months |
| Repair requests typed from scratch | One button creates a pre-filled request and detects warranty cases |
| Urgent jobs lost | Escalation email to the service manager after 24 hours without response |
| Everyone sees everything | Role hierarchy, private sharing and field-level security |
| No numbers | Two live dashboards for sales and service |

---

## See it work

### Won deal → sold machine → booked maintenance

<p align="center"><img src="docs/images/demo-deal-won.gif" alt="Deal won automation" width="900"></p>

One stage change runs the whole chain: workflow rule → handover task and thank-you email → Deluge function `onDealWon` → machine updated → maintenance request created.

<table>
  <tr>
    <td width="33%"><img src="docs/images/01-deal-won.jpg" alt="Deal won"></td>
    <td width="33%"><img src="docs/images/02-machine-sold.jpg" alt="Machine sold"></td>
    <td width="33%"><img src="docs/images/03-maintenance-request.jpg" alt="Maintenance request"></td>
  </tr>
</table>

### One-click service request with warranty detection

<p align="center"><img src="docs/images/demo-service-button.gif" alt="Create Service Request button" width="900"></p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/04-button-warranty.jpg" alt="Button result message"></td>
    <td width="50%"><img src="docs/images/05-button-result.jpg" alt="Pre-filled request"></td>
  </tr>
</table>

---

## Solution design

### Data model

<p align="center"><img src="docs/images/diagram-data-model.png" alt="Data model" width="900"></p>

| Module | Type | Purpose |
|---|---|---|
| **Machines** | Custom | Stock units with serial number, category, price, status, customer, warranty and service dates |
| **Service Requests** | Custom | Repair, warranty and maintenance jobs with SLA timestamps |
| **Deals** | Standard + lookup | Each deal is linked to one machine; a lookup filter hides machines that are already **Sold** |
| Accounts, Contacts | Standard | Farms and their people |

Also configured: page layouts with sections and tooltips, trimmed Quick Create forms, related lists, a dedicated **Equipment and Service** folder in the teamspace.

### Data quality

- **Validation rule:** a machine with status *Sold* cannot be saved without a Customer
- **Unique** serial number; required model, serial number, status and priority
- **Custom views:** *Open Requests* (by due date), *Overdue Requests*, *Available for Sale*, *Upcoming Maintenance*

<table>
  <tr>
    <td width="50%"><img src="docs/images/11-validation-rule.jpg" alt="Validation rule"></td>
    <td width="50%"><img src="docs/images/12-open-requests-view.jpg" alt="Open requests view"></td>
  </tr>
</table>

---

## Security model

<p align="center"><img src="docs/images/diagram-roles.png" alt="Role hierarchy" width="760"></p>

| What | Sales Rep | Service Technician |
|---|---|---|
| Deals | Own deals only | **No access** |
| Machines | All, read-only, can create service requests from them | All, can update service data |
| Machine price | Visible | **Hidden** (field-level security) |
| Service Requests | Requests of their customers, **read-only**, shared through the *Sales Rep* user field | Only requests assigned to them |
| Accounts / Contacts | All read, edit own | Read-only |
| Products | — | Parts catalog, view-only, **prices hidden** |

- **Default sharing:** Deals, Leads, Service Requests are *Private*; Accounts and Contacts are *Public Read Only*; Machines are *Public*, and edit rights come from the profile
- **Sharing rule:** requests from the Service Manager branch are shared read-only with the Sales Manager
- **User-field sharing:** the sales rep named on a request can see it without seeing the rest of the service desk

<table>
  <tr>
    <td width="50%"><img src="docs/images/15-technician-no-price.jpg" alt="Technician sees no price"></td>
    <td width="50%"><img src="docs/images/16-technician-own-requests.jpg" alt="Technician sees own requests only"></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/19-sales-rep-machine-lookup.jpg" alt="Sales rep machine lookup"></td>
    <td width="50%"><img src="docs/images/10-technician-profile.jpg" alt="Technician profile"></td>
  </tr>
</table>

---

## Automation

<p align="center"><img src="docs/images/diagram-automation.png" alt="Automation flows" width="960"></p>

### Workflow rules

| Rule | Trigger | Actions |
|---|---|---|
| **Deal Won – Follow-up** | Stage changes to *Closed Won* | Handover task for the deal owner (+3 days, high priority) · thank-you email from a template · Deluge `onDealWon` |
| **Urgent SR – Escalation after 24h** | Request is *Urgent*, *New*, no first response | Scheduled action after 1 day: escalation email. Cancelled automatically when the request is picked up |
| **SR – Track Response and Resolution Times** | Request created or edited with status other than *New* | Deluge `trackServiceTimes` |

### Deluge functions

| Function | Type | What it does |
|---|---|---|
| [`on_deal_won.dg`](functions/on_deal_won.dg) | Workflow | Marks the linked machine *Sold*, sets customer, sold date, 2-year warranty and next service date, sets the deal closing date, creates a *Scheduled Maintenance* request with customer, contact and sales rep |
| [`create_service_request_from_machine.dg`](functions/create_service_request_from_machine.dg) | Button | Creates a pre-filled request from a machine: customer, first contact, account owner as sales rep, due in 3 days. Type is **Warranty** while the warranty is valid, otherwise **Repair** |
| [`track_service_times.dg`](functions/track_service_times.dg) | Workflow | Stamps *First Response At* when a request leaves *New* and *Resolved At* when it is resolved or closed, only once |

More detail on arguments and design choices: [`functions/README.md`](functions/README.md).

<table>
  <tr>
    <td width="50%"><img src="docs/images/06-workflow-deal-won.jpg" alt="Deal Won workflow"></td>
    <td width="50%"><img src="docs/images/07-workflow-escalation.jpg" alt="Escalation workflow"></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/13-technician-before.jpg" alt="Request before"></td>
    <td width="50%"><img src="docs/images/14-technician-after.jpg" alt="Request after, timestamp set"></td>
  </tr>
</table>

### Emails the automation sends

Real emails received in the demo mailbox. The escalation delay was set to 2 minutes for this capture and then returned to 24 hours.

<table>
  <tr>
    <td width="33%"><img src="docs/images/21-email-thank-you.jpg" alt="Thank-you email to the customer"></td>
    <td width="33%"><img src="docs/images/22-email-task-notification.jpg" alt="Task notification to the sales rep"></td>
    <td width="33%"><img src="docs/images/23-email-escalation.jpg" alt="Escalation email"></td>
  </tr>
</table>

---

## Dashboards

| Dashboard | Components |
|---|---|
| **Sales Overview** | Won Revenue · Open Pipeline Value · Machines in Stock · pipeline funnel by stage · machines by status · top sales reps · machines by category |
| **Service Overview** | Open Requests · Urgent Open · Overdue Requests · open requests by priority · workload by technician · requests by type · requests by status |

Both dashboards respect the sharing model: a sales rep opening *Sales Overview* sees only his own revenue and pipeline.

<table>
  <tr>
    <td width="50%"><img src="docs/images/17-sales-dashboard.jpg" alt="Sales dashboard"></td>
    <td width="50%"><img src="docs/images/18-service-dashboard.jpg" alt="Service dashboard"></td>
  </tr>
</table>

<details>
<summary><b>More screenshots</b>: Deluge editor, role hierarchy, sales rep's dashboard</summary>
<br>
<img src="docs/images/08-deluge-editor.jpg" alt="Deluge editor">
<img src="docs/images/09-role-hierarchy.jpg" alt="Role hierarchy">
<img src="docs/images/20-sales-rep-dashboard.jpg" alt="Sales rep dashboard">
</details>

---

## How to verify

Step-by-step test scenarios with expected results for every rule, function and permission are in [`docs/test-scenarios.md`](docs/test-scenarios.md). The implementation notes, including one non-obvious permission issue and how it was found, are in [`docs/implementation-notes.md`](docs/implementation-notes.md).

## Repository structure

```
.
├── README.md
├── assets/                 banner
├── data/                   CSV import files (fictional)
├── docs/
│   ├── images/             annotated screenshots and GIFs
│   ├── implementation-notes.md
│   └── test-scenarios.md
└── functions/              Deluge source code
```

## Test data

6 accounts, 6 contacts, 12 machines, 12 deals across all stages and 12+ service requests, including overdue and urgent ones. Import order and field mapping: [`data/README.md`](data/README.md).

## Tech

Zoho CRM Enterprise · Deluge · Workflow Rules (instant and scheduled actions) · Custom Modules · Lookup Filters · Custom Buttons · Email Templates · Roles, Profiles, Field-Level Security, Sharing Rules, User-Field Sharing · Validation Rules · Custom Views · Reports and Dashboards

---

<sub>Built by <a href="https://github.com/aporechnaia">@aporechnaia</a>, CRM developer (Creatio, Zoho). Demo org with fictional data; not affiliated with any real company.</sub>
