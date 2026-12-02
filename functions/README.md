# Deluge functions

All three functions use only built-in `zoho.crm.*` tasks, so they need no connections or OAuth setup.

## onDealWon

| | |
|---|---|
| File | [`on_deal_won.dg`](on_deal_won.dg) |
| Category | Automation |
| Called by | Workflow rule *Deal Won – Follow-up* |
| Argument | `dealId` (Int) = `Deals.Deal Id` |

Steps:

1. Reads the deal and its **Machine** lookup. Stops quietly if there is no machine.
2. Updates the machine: Status *Sold*, Sold Date today, Next Service Due today + 6 months, Warranty Until today + 2 years, Customer = deal account.
3. Sets the deal **Closing Date** to today, so reports show the real close date.
4. Creates a *Scheduled Maintenance* request for the next service date and copies Customer, Contact and the deal owner as Sales Rep.

## createServiceRequestFromMachine

| | |
|---|---|
| File | [`create_service_request_from_machine.dg`](create_service_request_from_machine.dg) |
| Category | Button |
| Placement | **Create Service Request** on the Machine detail page |
| Profiles | Administrator, Sales Rep, Service Technician |
| Argument | `machineId` (String) = `Machines.Machine Id` |
| Returns | Message shown to the user |

Steps:

1. Reads the machine.
2. Chooses the type: **Warranty** if Warranty Until is today or later, otherwise **Repair**. Dates are compared as `yyyyMMdd` numbers, which avoids string comparison issues.
3. If the machine has a customer, fills Customer, the account owner as Sales Rep and the first related Contact.
4. Creates the request with Priority *Medium*, Status *New*, due in 3 days, and returns a confirmation or the API error.

## trackServiceTimes

| | |
|---|---|
| File | [`track_service_times.dg`](track_service_times.dg) |
| Category | Automation |
| Called by | Workflow rule *SR – Track Response and Resolution Times* (create or edit, repeat on every edit, Status is not *New*) |
| Argument | `requestId` (Int) = `Service_Requests.Service Request Id` |

Steps:

1. Reads the request.
2. Sets **First Response At** if the status is no longer *New* and the field is empty.
3. Sets **Resolved At** if the status is *Resolved* or *Closed* and the field is empty.
4. Updates the record only when something changed, so it never loops or overwrites the first values.

The timestamp is written with the org time zone offset (`+04:00` in the demo org); change it to your org's offset when reusing the code.
