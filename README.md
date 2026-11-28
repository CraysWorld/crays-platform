# CRAYS Platform

### The software connecting CRAYS people, places and operations.

CRAYS develops applications for individuals, members, guests and the teams running community and hospitality projects. This repository brings together shared application code and the integrations behind documents, commerce, stays, finance and project work.

[Product vision](docs/product-vision.md) · [Find a component](#find-a-component) · [Service guides](docs/services/README.md) · [Architecture](docs/architecture.md) · [Contributing](CONTRIBUTING.md)

## The businesses and the applications

**Clubs, Gym, Coffee and Shop/Retail** are the four customer businesses. Personal, Member and Work are the application areas connecting their customer and operator journeys.

The [Agentic Life product vision](docs/product-vision.md) explains how Chuck assistance, purpose-based introductions, places and services are intended to work together. It also describes the wider journey from property assessment to opening a location.

## The product areas

- **Personal** connects places, conversations, training and personal tools, including Chuck assistance.
- **Member** brings together membership, club and gym experiences, activities, services and documents.
- **Work** supports the teams handling projects, hospitality, finance and day-to-day operations.
- **Pro** introduces business concepts and partnerships through its [separate website repository](https://github.com/CraysWorld/crays-pro).

The shared account-based experiences use [one Member sign-in](https://member.crays.world). A person's role determines which member, company or property information they can access.

## A connected workflow

An activity offered by a club touches several parts of the system. The member-facing application presents the offer and booking journey. The commerce integration handles the order. Business integrations carry the relevant result into accounting or follow-up tasks.

CRAYS implements the application experience and the connections between these systems. Each service keeps responsibility for its own records: an order, a booking, an accounting entry and a project task are related records with different purposes.

The [architecture guide](docs/architecture.md) explains these relationships. Individual service guides describe their implementation and development scope.

## Find a component

| What you want to work on | Where to start |
| --- | --- |
| Shared web pages, account routes and application APIs | [Web application](apps/web/README.md) |
| Personal interfaces and tools | [Personal frontend](apps/personal/README.md) |
| Member and Club browser interfaces | [Club/Member module](modules/club-member/README.md) |
| Membership and sign-in | [Identity guide](docs/services/identity.md) |
| Training, nutrition, wearable data and studio operations | [Gym tools and journeys](docs/services/gym-training-health.md) |
| Chuck, OpenClaw, skills and governed assistance | [Agents and skills](docs/services/agents-and-skills.md) |
| Programmes, events, sessions and speakers | [Buzz and Events](docs/services/buzz.md) |
| Product and tool coverage, including AWS observations | [Component inventory](docs/component-inventory.md) |
| Carts, orders and commerce | [Vendure and commerce](docs/services/commerce.md) |
| Hotel and accommodation content | [Qlo hospitality](docs/services/qlo.md) |
| Finance and business administration | [Frappe / ERPNext](docs/services/frappe.md) |
| Projects and operational tasks | [Plane](docs/services/plane.md) |
| Documents and collaboration | [Nextcloud](docs/services/nextcloud.md) |
| Chuck and personal assistance | [Personal and Chuck](docs/services/personal-and-chuck.md) |
| Social communication and native connectivity | [Network guide](docs/services/network.md) |
| Social publishing | [Delivery and Postiz](docs/services/delivery-and-social.md) |

Independent websites and native apps have their own repositories. Use the [CRAYS repository guide](https://github.com/CraysWorld/.github/blob/main/docs/repositories.md) to find them.

## How to read the code

| Directory | Contents |
| --- | --- |
| [apps/](apps) | Shared web and Personal applications. |
| [modules/](modules) | Browser modules built separately from their host applications. |
| [services/](services) | Application gateways, adapters and runtime components. |
| [docs/services/](docs/services/README.md) | Explanations of each integration and its code entry points. |
| [operations/](operations/README.md) | Build, migration and recovery programs with their original instructions. |

Some component directories preserve a particular source version. Read the component's README before selecting a build or changing an integration. Exact versions are recorded in the [source catalog](docs/source-index.json).

## Make a contribution

Choose one component and read its setup instructions. There is no single command that starts every CRAYS application and external service.

A small starting task is the [Qlo projection-test exercise](CONTRIBUTING.md#a-small-first-test), which uses local sample data. Other useful contributions include accessible interfaces, clearer error messages, integration tests and documentation that explains a real user journey.

[Contributing](CONTRIBUTING.md) · [Development and releases](docs/development-and-releases.md) · [Component licenses](LICENSING.md) · [Source availability](https://github.com/CraysWorld/.github/blob/main/docs/source-and-license-status.md)
