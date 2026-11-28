# CRAYS: from an intention to a shared experience

Someone arriving in a new city may want a place to stay, time to train, somewhere to work and people to meet. Today, organising that day often means moving between several accounts, searches, messages and booking systems.

CRAYS is being developed around the connected intention. A person describes what they want to do, explores suitable options, chooses what happens next and keeps the resulting conversations, bookings and records together.

This is the idea behind **Agentic Life**: personal assistance connected to real people, places and services. The sections below describe the product direction; implementation and availability are documented separately in the [service guides](services/README.md).

## Four businesses, one connected experience

| Business | Customer experience | Work behind it |
| --- | --- | --- |
| **Clubs** | Discover a place, plan a stay, join activities, use services and stay connected afterwards. | Reservations, arrivals, guest requests, housekeeping, maintenance and shift handovers. |
| **Gym** | Manage membership, follow training, record sessions, explore nutrition and review progress. | Classes, coaching, member support, equipment and studio operations. |
| **Coffee** | Find a location, choose and customise an item, order, collect and find the receipt. | Menus, preparation queues, ingredient availability, store routines and service recovery. |
| **Shop / Retail** | Discover and compare products, buy, receive, return and obtain support. | Catalogues, stock, fulfilment, suppliers, returns and accounting. |

These are the four customer businesses. **Personal, Member and Work** describe application areas through which people use the system. **Pro** is the professional entry point for developing the network and its locations.

One person may be a Gym member, a Coffee customer, a Club guest and an employee. The shared account connects those relationships while keeping their permissions and private information separate.

## Chuck helps carry a task through

Chuck is the personal-assistance part of CRAYS. The ambition goes beyond answering questions: clarify a request, find relevant information, prepare choices, perform an authorised action and follow its result.

The planned interaction combines voice and text with useful visual views. A conversation can lead to a map, a person, a room offer, a training plan or an order. People can compare options and return to the same task without explaining everything again.

A member might ask for an evening with a workout, dinner and company. Chuck could help assemble suitable choices. Booking a class, ordering food and sending an introduction would each need the appropriate decision and authority.

The difference between a suggestion and an action should remain visible. A prepared booking is not a confirmed reservation. A payment with an uncertain result needs investigation before another attempt. Tasks should also be correctable, pausable and stoppable.

[Explore Personal and Chuck](services/personal-and-chuck.md)

## The implementation behind Chuck

**OpenClaw** is the agent foundation within this work. CRAYS connects it to approved skills, Core identity and business context, broker/workflows and the specialist systems that perform the actual task. Web and native interfaces, memory controls and communication channels are separate parts of that implementation.

**Hermes** describes the separate evaluation and improvement-lab direction: permitted redacted outcomes can inform reviewed skill proposals. It does not imply an installed live-learning service.

[Chuck, OpenClaw and skills](services/agents-and-skills.md)

## Training, health and nutrition have their own depth

Gym includes plans and live workouts, history and progression, coaching, habits, challenges, learning, private reports and the studio working day. Its source and requirements connect **TRAIN, wger, OpenWearables, Apple Health and other wearable sources**, exercise/media material and recipe/nutrition corpus work.

The retained register also names **OpenTrain, OpenBody, OpenSet and RepDB**. Those names need their exact source and adoption records; they must not disappear from the product explanation or imply automatic current availability. Nutrition and recipe images retain their own provenance and publication rights.

[Gym tools and journeys](services/gym-training-health.md)

## Connections begin with a purpose

The planned Connections experience distinguishes three purposes:

- **Socializing:** informal conversation, shared interests and activities.
- **Business:** collaboration, customers, co-founders, specialists, mentors and professional introductions.
- **Dating:** romantic introductions for people who explicitly choose that context.

Each can be local to a venue or extend across selected communities. A person chooses where and for which purpose they are discoverable. Being in the same place should not automatically expose a private profile.

Suggestions should explain their relevance. Both people decide whether to accept an introduction before it becomes a conversation. Private conversations have their own space; the agent participates only when invited for a defined purpose.

Optional self-descriptions and personality perspectives belong under the person's control. They are intended to support conversation, not generate an unexplained overall grade or automatic hiring decision.

## A place becomes more than a map pin

A useful place view brings together location, pictures, facilities, services and relevant community activity. It can help someone move from discovery to a visit, then remain connected after leaving.

CRAYS's local-community concept links a physical venue with its digital communication space. Following a venue, belonging to its community, being present and having access to a paid service are four different relationships.

The longer-term local-network work explores communication through nearby devices and venue nodes when internet connectivity is weak. The interface must still distinguish a local message from a fully synchronised record or confirmed external booking.

[Communication and native projects](services/network.md)

## Social life without an endless feed

The social direction starts with a question: what did friends share, what happened at a venue, or which upcoming events fit a person's interests?

The aim is a focused selection from permitted sources, with a route back to the original content. Private bookings and access records should not become hidden material for a social recap.

Events, conversations and creator content can continue a relationship between visits. A workshop may lead to a group, a shared activity and a later return. Publishing assistance should show the content and intended audience before anything is sent.

## The complete service journey matters

An order should remain understandable after checkout. A customer may need its receipt, a change, a cancellation or help with a problem. The same continuity matters for a stay, membership or activity.

The longer-term product scope also includes loyalty benefits, guest passes, vouchers and company-funded allowances. Each needs a clear issuer, recipient, purpose, limit and validity period. A membership right, a voucher balance and money are different things.

Conventional payments and possible additional wallet or Bitcoin/Lightning options are distinct development topics. Mentioning them in the vision does not make them available payment methods.

## Programmes and events connect planning to participation

**Buzz** belongs to the event-management integration: schedules, speakers, tickets and check-in capabilities connect to CRAYS's programme, event and session context. Vendure handles commerce, the designated booking system owns capacity, ERPNext receives finance consequences and Plane supports production follow-up.

[Programmes and Buzz](services/buzz.md)

## Operators need an equally connected working day

A good guest experience depends on the work behind it. A host needs arrival information; a trainer needs the member context shared with them; a Coffee manager needs an accurate preparation queue.

CRAYS aims to make these tasks usable from a shared working interface while keeping the records in the responsible systems. Support should carry the relevant order, property or member context to the person handling it.

Independent operators retain their own seller responsibilities and business information. A shared brand does not make every operator's records available to every other operator.

[Business integrations](services/README.md)

## From a location idea to an operating business

CRAYS Pro includes the professional journey around property owners, franchise candidates, operators, suppliers and funding participants.

**Property Intelligence** is the planned evidence and assessment work within that journey. It connects property facts, location analysis, format suitability, economics, design and human review. Gym, Coffee, Retail and Clubs need separate assessments: a poor fit for one format need not rule out the others.

The wider journey continues through a reviewed project package, partner decisions, procurement and opening. Once a location operates, comparing plans with actual results can inform later projects.

The software should prepare evidence and coordinate decisions. Investment, lending, property and franchise commitments remain with the responsible people.

[CRAYS Pro source](https://github.com/CraysWorld/crays-pro) · [Repository guide](https://github.com/CraysWorld/.github/blob/main/docs/repositories.md)

## Control is part of the experience

People should be able to understand what is shared, with whom and for which purpose. Private health information must not silently become a dating profile, an employer report or marketing material.

The product direction includes inspecting and correcting saved information, withdrawing permissions, controlling notifications and recovering after device loss. Reliable assistance also means clear limits, useful error states and a human handover when needed.

## Reading further

[Platform overview](../README.md) · [Architecture](architecture.md) · [Service guides](services/README.md) · [Contributing](../CONTRIBUTING.md)

### Product sources

This explanation draws on *CRAYS Agentic Life — The complete product* (5 September 2026), especially pages 3–20 and 27–39, and *CRAYS 360-degree system landscape — Version 1* (working edition, evidence cutoff 20 September 2026), especially pages 6–8 and 41–60.

Those documents explain product scope and earlier development evidence. Their historical infrastructure choices, programme counts and internal valuation material are not adopted here as current facts. Current implementation versions belong in the linked component records.
