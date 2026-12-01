# Gym: training, nutrition, health and studio operations

CRAYS Gym connects an individual's training and wellbeing with membership, coaching and the people operating a studio. It includes a free personal experience as well as member, trainer, partner and staff workspaces.

## Follow the member's day

A member can prepare a plan, choose exercises, record a workout and return to its history and progression. Nutrition connects food and recipe discovery with portions, plans and a daily log. Health views bring together permitted activity, sleep and recovery observations. A trainer can propose a change; the member's decision remains separate from that proposal.

The wider Gym scope includes classes and bookings, challenges, habits, learning, private progress reports, appointments, membership, check-in, the Gym shop and studio operations. These are distinct journeys with their own implementation and acceptance records.

## The tools and data behind the experience

| Component or source | Role in the Gym programme |
| --- | --- |
| **CRAYS TRAIN** | Member training profiles, plans, workout sessions, history, progression and trainer proposals. TRAIN has its own data boundary; it is not another sign-in. |
| **wger** | Adopted source identity `wger-2.5-train`: exercise/media import and food/nutrition integration. The original provider and Nginx gateway were directly observed running on XL on 1 December 2026; the retained build package reports version2.5. Current AWS adoption is a separate mapping. |
| **OpenWearables** | Installed wearable/health-data platform. Direct package reads in the running XXL API and frontend both confirm version **0.7.0**. The retained historical source pin is `c79410a1f3f9906b55e1ab436c5bff4a42468d03`; the current inventory confirms API, frontend, worker, beat, Flower, Svix, PostgreSQL and Redis running. |
| **Apple Health and other wearable connections** | Original device/provider imports and observations. Apple import includes resumable uploads and receipts; a connection card alone does not establish a working import. |
| **OpenBody** | Adopted exercise-identity/ontology interchange component `@openbody/openbody-ts` 0.3.1, source identity `openbody-registry`. It is not an exercise-video catalogue. |
| **OpenSet** | Installed dependency `@diby/openset-validator` 1.1.2 for workout interchange validation. CRAYS retains plan authority. |
| **OpenTrain — name unresolved** | Retained user reference to an additional training tool. The source reconciliation explicitly does not identify it as OpenBody, OpenSet or CRAYS TRAIN. |
| **RepDB** | Retained exercise/media material and mappings, subject to the actual source and publication rights. |
| **Recipe1M+ / Nutrition1M+ programme** | Recipe and nutrition corpus work, ingredient/food matching, portions and images. Dataset possession does not grant publication rights. |
| **Vendure** | The Gym shop's products, cart and commerce orders. Membership, physical access and private health data have separate authority. |
| **Chuck / OpenClaw skills** | Assistance with permitted training and everyday tasks, through approved CRAYS operations and the member's choices. |

The original provider catalogue distinguishes Apple/Samsung SDK imports from OAuth connections. Provider names or an SDK count must not imply that every connection is currently enabled. Unavailable measurements remain unavailable rather than becoming zero or an invented recovery score.

## Nutrition1M+ and Recipe1M+

The nutrition programme connects food records, units and nutrient positions with diary entries, meal planning, portions and shopping/preparation context. The recipe programme connects ingredients, quantities, preparation instructions, nutrition matches and images. Recipe1M+ and Nutrition1M+ are substantial named data/integration scopes, not incidental fitness-page content.

The September master document reports 1,029,720 recipes, 13,735,679 image references and a signed wger inventory of 3,058,090 foods and 598,480 units. Those are historical source-reported counts rather than a fresh inventory of current AWS storage. The original sixteen-position nutrient contract, missing-value handling, provenance and commercial corpus/image rights remain important to publication.

## What CRAYS adds

CRAYS connects these tools through the person's account, member and studio relationships, purpose-specific permissions and traceable actions. Its own work includes training continuity, import reconciliation, trainer/member decisions, progress and habit views, private reports, notifications and recovery paths.

A health record shared with a trainer is not automatically available to an employer, social profile or marketing system. Withdrawal, exclusions, correction and deletion belong to the product journey.

## Source and current availability

The September master document describes substantial developed Gym software, including isolated import, reporting, privacy and recovery work. Those historical results do not certify the current deployed composition.

The 28 November cross-host check confirms OpenWearables running on XXL, and Gym Core/TRAIN PostgreSQL containers and TLS routes on AWS. The 1 December XL follow-up directly observed the running wger provider/gateway and retained installed OpenBody0.3.1/OpenSet1.1.2 source/runtime manifests. The original package/install records also establish RepDB work. Their current AWS adoption must be mapped from those originals; a missing named container on one AWS host does not establish a missing installation. Current authenticated member journeys and media/corpus rights remain separate checks.

The original XL audit directories also retain PWF, free-exercise-db/video candidates, OpenProgression and Liftosaur sources. These are comparison/source records, not evidence that all those applications are installed into CRAYS. They do not resolve the distinct OpenTrain name.

[Component inventory and evidence](../component-inventory.md) · [Product vision](../product-vision.md) · [Gym repository](https://github.com/CraysWorld/crays-gym) · [Services](README.md)
