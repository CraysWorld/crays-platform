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
| Social and place discovery | Nostr, Primal-derived applications, Explore, Stories/Olas, Reels/diVine, Blossom media, Postiz and Foursquare-only Spot development |
| Private messaging, calls and relays | WhiteNoise, Marmot/MDK/MLS, Nospeak-referenced Nostr/WebRTC calling, nostr-tools, Applesauce, NDK and fiatjaf’s Khatru relay fleet |
| Native and local connectivity | Separate iOS/Android/BLE projects and device-specific interfaces |
| Evaluation and improvement | Hermes design, redacted trace evaluation and reviewed skill proposals; no inferred live learning authority |
| Platform foundations | PostgreSQL, MariaDB-backed service families, AWS RDS/S3, MinIO, Redis/Valkey, Temporal, Elasticsearch, Caddy and application gateways |
| Supporting security and delivery | ClamAV scanning service, Svix webhook service and OpenWearables worker/scheduler/monitoring processes |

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
| XL Member observer returned an explicit fixed-command restriction on 28 November | That observer restriction was preserved. The documented archive access was subsequently located and used on 1 December, as described below |

These observations do not establish database contents, every logical schema, every AWS region/account or the absence of remaining Neon dependencies. A service marked running has not thereby passed login, rights, save/read/reload, booking, payment, privacy or recovery acceptance.

## XL source and service follow-up: 1 December 2026

The original documented archive access permits the bounded read of existing source catalogs. It is separate from the restricted Member-status observer. The follow-up read returned **12 archive catalogs and 23 running containers**; no service, key, permission, database or stored user record was changed.

- **wger** is actually present on XL: the provider and Nginx gateway are running. The provider image is labelled `crays/wger:2.5-c1fca6bdf77d`, and the retained build manifest reports package `wger` version `2.5`. This replaces the earlier placement uncertainty; it does not claim current AWS wger adoption.
- **OpenBody** has retained installed registry, standard and TypeScript-package directories; the TypeScript manifest reports `@openbody/openbody-ts 0.3.1`, with a separate CRAYS runtime directory.
- **OpenSet** has retained installed validator `1.1.2`, codegen/types `1.1.1` and a CRAYS validator-runtime directory.
- Existing **Member/Core APIs, the Club commerce BFF, Nextcloud test services, Caddy, PostgreSQL, Redis and MariaDB** service processes are also present on XL.
- **PWF, free-exercise-db/video candidates, OpenProgression and Liftosaur** appear in the training source-audit directories. Their presence is recorded as retained source/research; it does not prove installation into the customer journey or identify the unresolved “OpenTrain” name.

The archive catalogs retain code/Git/documentation, web, Chuck, Personal, finance/Club and provider recovery captures dated 9 November. They are historical recovery sources, not a current release choice. Windows migration documentation also identifies a private archived-chat-history file; chat histories are not application sources to publish. A full present-day source-to-GitHub comparison is still broader than this bounded read.

## Supporting tools that the short product table does not enumerate

| Component | Purpose | Evidence and scope |
| --- | --- | --- |
| **Auth0** | Shared sign-in and application-session integration | Declared web SDK and existing identity contracts; no new login acceptance performed. |
| **Caddy** | Edge/proxy and transport routing | Existing AWS edge container observed. |
| **ClamAV** | Malware-scanning service | `crays-b193-clamav` observed running on XXL on 28 November; no scan or document inspection executed. |
| **Documenso** | Signature requests and signature lifecycle | Documented integration scope and source contracts; this check does not establish a running independent Documenso service. |
| **Elasticsearch** | Search/index infrastructure for the delivery stack | Existing AWS service process observed. |
| **MinIO** | Object storage used by the Plane service family | Existing AWS Plane MinIO container observed. |
| **Nextcloud Office, Talk, Whiteboard and recording backend** | Document editing, calls, collaborative boards and recording support | Separate AWS service processes observed; their individual customer journeys remain separately qualified. The wider sources also reference Collabora/CODE. |
| **PostgreSQL and Redis/Valkey** | Persistent application data, caching and queues | Existing AWS and XXL service processes; each application retains its data/rights boundary. |
| **Stripe** | Payment, refund and split-related integration contracts | Existing commerce/finance source scope; a SaaS/API integration, not a self-hosted installed Stripe server or proof of completed payments. |
| **Svix** | Webhook delivery supporting OpenWearables | Existing `crays-b101-openwearables-svix` container observed on XXL. |
| **Temporal** | Durable workflow execution in the delivery stack | Existing AWS Temporal service process observed. |
| **Worker, beat and Flower components** | Background work, scheduling and monitoring in OpenWearables | Existing XXL processes observed with the OpenWearables stack. |

## Application libraries and engineering tools

These names come from the published [web package manifest](../apps/web/package.json) and [Personal package manifest](../apps/personal/source/package.json), plus the linked messaging source. They identify declared dependencies and source imports. They do not, by themselves, certify the package versions loaded by every running application. Transitive dependencies and complete licence notices belong with each component's original package/lock records.

| Layer | Named libraries and tools |
| --- | --- |
| Application and UI | **React, React DOM, Next.js, Vite, TypeScript**, Tailwind CSS, Radix UI, Refine, TanStack Query/Table, React Hook Form, dnd-kit, FullCalendar, Motion and use-gesture |
| API, validation and data | **GraphQL, GraphQL Yoga**, persisted-operations plugin, **Drizzle ORM/Kit, pg, Zod**, Auth0 Next.js SDK and noble/curves |
| Messaging and relays | **Applesauce, Khatru, Marmot/MDK, NDK, nostr-tools**, WebRTC and bbolt/BoltDB; see the [communication component map](services/network.md) for exact roles and reference/adoption boundaries |
| Documents, media and small utilities | **pdf-lib/fontkit**, QRCode, jsQR, fflate, React Markdown/remark-gfm, chess.js, clsx, class-variance-authority and tailwind-merge |
| Icons and fonts | **Lucide, Phosphor Icons**, Radix Icons and the Roboto font package; Phosphor Icons is distinct from the Nostr Phosphor reference |
| Development and verification | **Playwright, axe-core, Storybook, ESLint**, framework build tools and TypeScript checks |

The Gym packages and datasets **OpenBody, OpenSet, RepDB, wger, OpenWearables, Nutrition1M+ and Recipe1M+** are described in the [Gym guide](services/gym-training-health.md). **OpenTrain** remains an unresolved name in the retained requirements.

## Communication and media references

The [network guide](services/network.md) now names the concrete missing components: **WhiteNoise**, **Marmot/MDK/MLS**, **Nospeak** call signaling, **Olas** Stories, **diVine** Reels, **Khatru** relays and **Blossom** media. It also explains the supporting SDKs. Olas and diVine are pinned application references; Nospeak supplies a reviewed signaling reference in CRAYS source. None should be described as a complete foreign application installed into CRAYS solely from that relationship.

**0xchat, Iris, Bitchat, Phosphor and Nostube** remain documented comparison/reference entries. They are not silently promoted to installed services. Likewise, the presence of a project in the wider Nostr research atlas is not installation evidence. The full XL and Windows source reconciliation remains open.

## Source references

The product scope was cross-checked against both supplied PDFs: *CRAYS Agentic Life — The complete product* and *CRAYS 360-degree system landscape — Version 1*. Their September infrastructure and acceptance counts remain historical.

The review also used the existing Events implementation contract, Gym R01–R36 completion register, the current Gym handover, the original Health/Wearables source comparison and the preserved source checkpoints. These records expose real developed software as well as unfinished integration; they do not justify replacing either with a blanket “planned” or “complete” label.

[Gym tools and journeys](services/gym-training-health.md) · [Chuck, OpenClaw and skills](services/agents-and-skills.md) · [Buzz](services/buzz.md) · [Product vision](product-vision.md) · [All service guides](services/README.md)
