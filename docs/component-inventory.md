# CRAYS components: product role and implementation evidence

CRAYS combines its own applications and business rules with specialist tools. This map explains the breadth of that work and the evidence behind the component names. It separates an implemented source, an installed service and an accepted customer journey.

## Product map

| Area | Components and responsibilities |
| --- | --- |
| Personal assistance | Chuck interfaces, OpenClaw runtime/SDK, CRAYS skills, broker/workflows, memory/context and controlled tool execution |
| Identity and shared context | Auth0 sign-in, CRAYS Core / Business Context Graph, GraphQL/BFF, organisation, property, member and purpose-specific rights |
| Gym | TRAIN, wger, OpenWearables, original wearable/Apple Health imports, exercise/media sources, recipe/nutrition work, coaching, habits, reports, membership and studio operations |
| Programme and event management | Buzz, CRAYS Events/programme contracts, sessions, speakers, schedules, participation and check-in |
| Hospitality | Qlo, Club/member applications, property and stay context, Booking Core, availability and guest/operator workflows |
| Commerce | Vendure, catalogues, channels, carts and orders, with separate payment/refund and accounting integration |
| Finance and administration | Frappe / ERPNext, purchasing, suppliers, budgets, invoices, accounting and reconciliation |
| Relationships and professional work | Twenty CRM, CRAYS Pro, Property Intelligence and case/partner workflows |
| Delivery and opening projects | Plane, work items, milestones, assignments and operational follow-up |
| Documents and communication | Nextcloud files, Office, Calendar, Mail, Talk, Whiteboard and signature-related Documenso integration scope |
| Social and place discovery | Nostr, Primal-derived applications, Blossom media, Explore, Postiz and Foursquare-only Spot development |
| Native and local connectivity | Separate iOS/Android/BLE projects and device-specific interfaces |
| Evaluation and improvement | Hermes design, redacted trace evaluation and reviewed skill proposals; no inferred live learning authority |
| Platform foundations | PostgreSQL, AWS RDS, object storage, Redis/Valkey, Temporal, Elasticsearch and application gateways |

The Gym requirements also retain **OpenTrain, OpenBody, OpenSet, RepDB and Recipe1M+/Nutrition1M+** by name. OpenBody and OpenSet have concrete original package identities; OpenTrain remains an unresolved name. Current adoption is tracked separately rather than omitted or described as automatically working.

## AWS and XXL observation: 28 November 2026

The read-only inventory covered EC2, RDS, ECS and Systems Manager in eu-central-1 and eu-central-2; Amplify, Lambda, CodeCommit and ECR were also checked in the relevant regions and us-east-1. It included named containers on the AWS application host and XXL. It read no credentials, environment variables or customer records. The AWS host returned 95 running containers; XXL returned 27. Counts include transport and development processes, not 122 independent products.

| Observation | What it establishes |
| --- | --- |
| Application EC2 instance running; Systems Manager online | The inspected AWS application host is present and reachable |
| PostgreSQL RDS instance available | An AWS-managed PostgreSQL instance is available; not proof of every logical database or complete migration |
| ECS cluster present, no services/tasks returned | The cluster exists; the inspected workloads must not all be described as ECS services |
| Vendure API and worker running | Commerce service processes present |
| Qlo web/database and current gateway/reference running | Hospitality service processes present |
| Frappe web, frontend, worker, scheduler, realtime and supporting stores running | Frappe service family present; not an independently read installed-app list |
| Twenty API and Redis running | CRM service processes present |
| Plane API, web, admin, live, space, proxy and supporting stores running | Project-work service processes present |
| Nextcloud web/cron, Talk, Office, Whiteboard and supporting stores running | Collaboration service processes present |
| Postiz application/orchestrator and Temporal/Elasticsearch running | Publishing and workflow service processes present |
| Gym Core/TRAIN databases and TLS routes running | Gym data/transport foundations present; not authenticated training acceptance |
| Member, Personal and Work database containers and shared application/transport containers present | Multiple application/data boundaries coexist on AWS |
| OpenWearables API, frontend, worker, beat, Flower, Svix, PostgreSQL and Redis running on XXL | A current installed stack is directly observed on XXL; its absence from the AWS host's container names is not absence of the product |
| Buzz/Frappe event web, frontend, realtime and worker running on XXL | An Events development stack is directly observed, distinct from the AWS Frappe service family |
| Original wger, OpenBody, OpenSet and RepDB package/source records | Adopted components exist; source identity and historical install records must be joined to current placement rather than inferred from a container name |
| Two Amplify apps in Frankfurt, one CodeCommit repository and 25 ECR repositories in Zurich | Hosting, source and image records exist in different AWS services; an image repository is not a current preferred-source GitHub checkpoint |
| XL observer returned an explicit fixed-command restriction | XL was not fully inventoried. That restriction was preserved; no alternative identity or access path was attempted |

These observations do not establish database contents, every logical schema, every AWS region/account or the absence of remaining Neon dependencies. A service marked running has not thereby passed login, rights, save/read/reload, booking, payment, privacy or recovery acceptance.

## Source references

The product scope was cross-checked against both supplied PDFs: *CRAYS Agentic Life — The complete product* and *CRAYS 360-degree system landscape — Version 1*. Their September infrastructure and acceptance counts remain historical.

The review also used the existing Events implementation contract, Gym R01–R36 completion register, the current Gym handover, the original Health/Wearables source comparison and the preserved source checkpoints. These records expose real developed software as well as unfinished integration; they do not justify replacing either with a blanket “planned” or “complete” label.

[Gym tools and journeys](services/gym-training-health.md) · [Chuck, OpenClaw and skills](services/agents-and-skills.md) · [Buzz](services/buzz.md) · [Product vision](product-vision.md) · [All service guides](services/README.md)
