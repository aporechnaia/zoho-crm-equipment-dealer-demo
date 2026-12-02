# Test data

All records are fictional. Domains use the reserved `.example` TLD. User emails are placeholders: map them to the users of your org during import.

| Order | File | Module | Records | Notes |
|---|---|---|---|---|
| 1 | `1_accounts.csv` | Accounts | 6 | Farms and agricultural companies |
| 2 | `2_contacts.csv` | Contacts | 6 | Map **Account Name** to the existing account |
| 3 | `3_machines.csv` | Machines | 12 | Map **Customer** to Accounts; sold machines must have a customer (validation rule) |
| 4 | `4_deals.csv` | Deals | 12 | Map **Machine**, **Account Name**, **Contact Name**. Import Closed Won deals with the lookup filter temporarily off, because their machines are already Sold |
| 5 | `5_service_requests.csv` | Service Requests | 12 | Map **Machine**, **Customer**, **Contact**, owner and **Sales Rep** users |

Placeholder users:

| Placeholder | Role / Profile |
|---|---|
| `sales.rep@greenfield.example` | Sales Rep |
| `technician@greenfield.example` | Service Technician |

Descriptions use ` - ` instead of commas to keep the CSV simple.
