# Test scenarios

Each scenario lists the user to log in as, the steps and the expected result. All scenarios were run in the demo org.

| # | Area | User |
|---|---|---|
| 1 | Deal won automation | Admin or Sales Rep |
| 2 | Lookup filter on Deal → Machine | Sales Rep |
| 3 | Validation rule on Machine | Admin |
| 4 | Create Service Request button | Any profile with the button |
| 5 | Response and resolution timestamps | Service Technician |
| 6 | Escalation after 24 hours | Admin |
| 7 | Technician permissions | Service Technician |
| 8 | Sales rep permissions | Sales Rep |
| 9 | Dashboards follow sharing | Sales Rep, Service Technician |

---

## 1. Deal won automation

**Precondition:** an open deal linked to a machine with status *In stock* or *Reserved*, with an account and a contact.

1. Open the deal → **Edit** → set **Stage** to *Closed Won* → **Save**.
2. Refresh the deal.
3. Open the linked machine.
4. Open the machine's **Service Requests** related list.

**Expected**

| Where | Result |
|---|---|
| Deal | Closing Date = today · open task *Arrange machine delivery and handover* due in 3 days · one email in the Emails related list |
| Contact's mailbox | Thank-you email from the *Deal Won – Thank You* template |
| Machine | Status = *Sold* · Customer = deal account · Sold Date = today · Warranty Until = today + 2 years · Next Service Due = today + 6 months |
| New service request | Subject *Scheduled maintenance – <machine>* · Type *Scheduled Maintenance* · Priority *Medium* · Status *New* · Due Date = next service date · Customer, Contact and Sales Rep copied from the deal |

**Edge case:** a deal without a machine. The function logs *has no machine, nothing to update* and changes nothing.

## 2. Lookup filter on Deal → Machine

1. Log in as the sales rep → **Deals** → **Create Deal**.
2. Click the **Machine** lookup.

**Expected:** only machines with status *In stock* or *Reserved* are listed. Sold machines cannot be picked.

## 3. Validation rule on Machine

1. Open a machine with status *In stock* and an empty Customer → **Edit**.
2. Set **Status** to *Sold*, leave **Customer** empty → **Save**.

**Expected:** the record is not saved; the message *A sold machine must have a Customer.* appears under the Customer field.

## 4. Create Service Request button

| Case | Machine | Expected Type |
|---|---|---|
| a | Sold, Warranty Until in the future | *Warranty* |
| b | Warranty expired or empty | *Repair* |

1. Open the machine → click **Create Service Request**.

**Expected**

- Message *Service request created (Warranty)* or *(Repair)*, *due in 3 days*
- New request in the machine's related list with Machine, Customer, first Contact of the account, Sales Rep = account owner, Priority *Medium*, Status *New*, Due Date = today + 3 days

## 5. Response and resolution timestamps

1. Log in as the technician and open one of your requests with status *New*.
2. **Edit** → Status *In Progress* → **Save** → refresh.
3. **Edit** → Status *Resolved* → **Save** → refresh.
4. Change the status again.

**Expected:** after step 2 **First Response At** is filled; after step 3 **Resolved At** is filled; step 4 does not overwrite either value.

## 6. Escalation after 24 hours

1. Create a request with Priority *Urgent* and Status *New*.
2. Do not change it for 24 hours.

**Expected:** the service manager receives the *SR Escalation – No Response 24h* email. If the status changes before that, the scheduled action is cancelled because the criteria no longer match.

*Shortcut for testing:* temporarily set the scheduled action to a few minutes, then set it back to 1 day.

## 7. Technician permissions

Log in as the Service Technician.

| Check | Expected |
|---|---|
| Left menu | No Deals, Quotes, Invoices |
| Service Requests list | Only requests he owns |
| Machine record | All machines visible, **Price** field not shown, **Edit** available |
| Products | View only, Unit Price and Commission Rate not shown |
| Account record | No **Edit** button |
| Own request | Can edit and save |

## 8. Sales rep permissions

Log in as the Sales Rep.

| Check | Expected |
|---|---|
| Deals | Only his own deals |
| Machines | All machines visible, read-only, **Create Service Request** button available |
| Service Requests | Requests where he is the *Sales Rep*, read-only |
| Accounts | All visible, edit only his own |

## 9. Dashboards follow sharing

Open **Analytics → Sales Overview** as the sales rep and **Service Overview** as the technician.

**Expected:** the numbers include only records the user can access (for example, Won Revenue shows the rep's own won deals, not the company total).
