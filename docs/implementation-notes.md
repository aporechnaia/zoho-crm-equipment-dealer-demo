# Implementation notes

Decisions made during the build and why.

## Custom modules instead of Products and Cases

Zoho already has **Products** and **Cases**, but they did not fit:

- A Product is a catalog item, while the dealer needs to track **individual units** with a serial number, an owner, a warranty and a service history. That is the custom **Machines** module.
- Cases are support tickets about a customer. Service requests here are about a **specific machine**, carry a type (repair, warranty, scheduled maintenance) and need response and resolution timestamps. That is the custom **Service Requests** module.

Products stay in use as a read-only parts catalog for technicians.

## Where the logic lives

| Need | Tool | Why |
|---|---|---|
| Task and email on a won deal | Workflow instant actions | No code needed, easy for an admin to change the template or due date |
| Update another module, compute dates, create a related record | Deluge | Workflow field updates cannot write to a lookup record or create records with computed values |
| Escalation | Workflow scheduled action | Zoho cancels the pending action automatically when the record stops matching the criteria |
| Response and resolution timestamps | Deluge from a workflow | Needs *set only if empty* logic, which field updates cannot express |
| Data quality | Validation rule and lookup filter | Blocks bad data at entry instead of cleaning it later |

## Security choices

- **Private** sharing for Deals and Service Requests is the default; access is opened up only where there is a business reason.
- The sales rep needs to see service history for his customers but must not change it, so the request carries a **Sales Rep** user field with **read-only user-field sharing**.
- Technicians must not see prices, so the **Price** field on Machines and the price fields on Products are **hidden** for the Service Technician profile.
- Machines are **Public** at the sharing level and edit rights are controlled by the profile: technicians update service data, sales reps cannot edit machines at all.

## A non-obvious permission issue

During testing the technician could open his own service requests but every save failed with *Permission Denied*. Through the API the same update returned `CANNOT_PERFORM_ACTION`, even for a record he had just created himself, and even for his own tasks.

How it was narrowed down:

1. Profile permissions, field permissions, layout assignment, record locks, approval state and validation rules were all checked and looked correct.
2. Workflow rules, the sharing rule and user-field sharing were switched off one at a time. The error stayed.
3. Assigning the user the standard profile made the save work, so the cause was inside the custom profile.
4. Module permissions were turned back on in groups and then one by one. The save started working as soon as the profile had **view access to Products**.

The fix: give technicians view-only access to Products, presented as a parts catalog, and hide the price fields there. Data access did not widen anywhere else. Everything switched off during the search was restored.

## Deployment to another org

Zoho CRM has no package export like some other platforms. To move this setup to a production org you would:

1. Use a **Sandbox** and *Deploy* for modules, fields, layouts, rules and functions (Enterprise and above).
2. Or recreate the configuration by hand from this document, then paste the Deluge code from [`functions/`](../functions/) and re-link the function arguments.
3. Import data with the CSV files in [`data/`](../data/) in the documented order.
