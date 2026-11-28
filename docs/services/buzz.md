# Buzz: programmes and events

Buzz supplies event-management capabilities within CRAYS's Frappe-based integration work. CRAYS connects those capabilities to programme planning, property context, member/public discovery and the work required to deliver an event.

## From a programme to participation

An operator plans a programme, its dated events and sessions, speakers or contributors, schedules and participation. Members and guests need the relevant description, availability, booking result and follow-up.

The retained Events contract names Buzz for event, schedule, speaker, ticket and check-in capabilities, with extensions where the original programme/session semantics need them. The source contains a scoped Buzz read adapter and native installation/port contributions.

## How it fits with the other systems

| Responsibility | System boundary |
| --- | --- |
| Identity, organisation/property access and programme context | CRAYS Core and the original Events contracts |
| Event-management capabilities | Buzz through its qualified Frappe integration |
| Sellable offers, prices, carts, orders and payment outcomes | Vendure and the existing payment integration |
| Holds, bookings and capacity | The designated booking authority for that booking type |
| Budgets, suppliers, invoices and accounting | Frappe / ERPNext |
| Production tasks, milestones and assignments | Plane |
| Files and collaborative documents | Nextcloud |

A programme, a dated event, a session and a sellable offer are related records rather than interchangeable names. Buzz's payment dependency does not create a second payment or capacity authority.

## Reading the implementation

Buzz belongs in the Events integration, alongside its programme and property access rules. The provider model by itself does not prove tenant isolation or a successful member booking.

The original source records include native Buzz model/port work. The 28 November XXL check directly confirms a running Buzz/Frappe Events stack: web, frontend, realtime and worker, with supporting database/cache/queue services. The 28 November AWS inventory shows the Frappe web, worker, scheduler, frontend and realtime service family; it does not independently verify the installed app list or all Buzz user journeys. Those claims remain with the exact Events/native acceptance records.

[Service map](README.md) · [ERPNext](frappe.md) · [Commerce](commerce.md) · [Component inventory](../component-inventory.md)
