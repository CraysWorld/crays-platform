# Gym: training, nutrition, health and studio operations

CRAYS Gym connects an individual's training and wellbeing with membership, coaching and the people operating a studio. It includes a free personal experience as well as member, trainer, partner and staff workspaces.

## Follow the member's day

A member can prepare a plan, choose exercises, record a workout and return to its history and progression. Nutrition connects food and recipe discovery with portions, plans and a daily log. Health views bring together permitted activity, sleep and recovery observations. A trainer can propose a change; the member's decision remains separate from that proposal.

The wider Gym scope includes classes and bookings, challenges, habits, learning, private progress reports, appointments, membership, check-in, the Gym shop and studio operations. These are distinct journeys with their own implementation and acceptance records.

## The tools and data behind the experience

| Component or source | Role in the Gym programme |
| --- | --- |
| **CRAYS TRAIN** | Member training profiles, plans, workout sessions, history, progression and trainer proposals. TRAIN has its own data boundary; it is not another sign-in. |
| **wger** | Exercise and food/nutrition integration, including source attribution, units and media qualification. Its data and permissions remain distinct from CRAYS member records. |
| **OpenWearables** | Wearable-provider integration and health-data ingestion, with connection, consent, import and withdrawal boundaries. |
| **Apple Health and other wearable connections** | Original device/provider imports and observations. Apple import includes resumable uploads and receipts; a connection card alone does not establish a working import. |
| **OpenTrain, OpenBody and OpenSet** | Named entries in the retained Gym provider/requirements register. Their exact package identity, CRAYS integration role and current AWS installation need reconciliation before presenting them as available services. They must not be silently omitted or treated as aliases for TRAIN. |
| **RepDB** | Retained exercise/media material and mappings, subject to the actual source and publication rights. |
| **Recipe1M+ / Nutrition1M+ programme** | Recipe and nutrition corpus work, ingredient/food matching, portions and images. Dataset possession does not grant publication rights. |
| **Vendure** | The Gym shop's products, cart and commerce orders. Membership, physical access and private health data have separate authority. |
| **Chuck / OpenClaw skills** | Assistance with permitted training and everyday tasks, through approved CRAYS operations and the member's choices. |

The original provider catalogue distinguishes Apple/Samsung SDK imports from OAuth connections. Provider names or an SDK count must not imply that every connection is currently enabled. Unavailable measurements remain unavailable rather than becoming zero or an invented recovery score.

## What CRAYS adds

CRAYS connects these tools through the person's account, member and studio relationships, purpose-specific permissions and traceable actions. Its own work includes training continuity, import reconciliation, trainer/member decisions, progress and habit views, private reports, notifications and recovery paths.

A health record shared with a trainer is not automatically available to an employer, social profile or marketing system. Withdrawal, exclusions, correction and deletion belong to the product journey.

## Source and current availability

The September master document describes substantial developed Gym software, including isolated import, reporting, privacy and recovery work. Those historical results do not certify the current deployed composition.

The 28 November AWS inventory confirms running Gym Core/TRAIN PostgreSQL containers and their TLS routes on the inspected application host. It does not establish a running wger, OpenWearables or OpenTrain container there. Current authenticated member journeys, provider adoption and media/corpus rights retain their separate open checks.

[Component inventory and evidence](../component-inventory.md) · [Product vision](../product-vision.md) · [Gym repository](https://github.com/CraysWorld/crays-gym) · [Services](README.md)
