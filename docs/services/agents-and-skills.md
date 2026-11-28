# Chuck, OpenClaw and skills

Chuck is the personal-assistance experience within CRAYS. OpenClaw supplies an agent foundation for coordinating conversations, model requests and tools. CRAYS supplies the identity, business context and controlled connections that let assistance work with its people, places and services.

## From a conversation to a result

A request can lead to a search, map, training plan, document, booking choice or operator task. The intended sequence is to understand the request, retrieve permitted context, prepare choices, obtain the necessary approval, invoke the responsible service and follow the result.

A skill defines a bounded capability in that sequence. It does not give an agent unrestricted access to a provider or database. A booking suggestion, an approved command and a confirmed booking are different states.

## The core pieces

| Piece | What it does |
| --- | --- |
| **Chuck interfaces** | Personal web and native interactions, including text, voice and useful visual views. |
| **OpenClaw runtime and SDK** | Conversation/tool orchestration and gateway integration. Upstream components remain separately attributed. |
| **CRAYS skills and tool contracts** | Bind a task to an approved operation, permitted inputs and a result the application can explain. |
| **Core / Business Context Graph** | Resolve the person, organisation, membership, property, purpose and authority relevant to the task. |
| **Owner-consumer and broker/workflows** | Carry permitted messages and tasks between application context and the existing gateway, retain attempts and reconcile results. |
| **Memory and personal context** | Retain only the information admitted for the chosen purpose, with inspection, correction and withdrawal controls. |
| **Channels and Nostr** | Connect conversations through their own identity, privacy and delivery boundaries. |
| **Hermes** | The separately described evaluation/learning-lab direction: redacted outcomes, evaluations and reviewed skill proposals. Installation and live learning are not established by the product documents. |

The product direction includes personal life assistance, member and guest service, operator work and professional/funding workflows. Each needs its own allowed context and actions. Access to one area does not grant access to the others.

## Read the implementation

[Personal and Chuck](personal-and-chuck.md) connects the frontend, owner-consumer, external SDK and preserved build inputs. [Network](network.md) explains communication and native connectivity. [Identity](identity.md) describes the shared account boundary.

The [OpenClaw and CRAYS integration repository](https://github.com/CraysWorld/crays-openclaw) contains the private development/source navigation. Its [28 November skill and Spot checkpoint](https://github.com/CraysWorld/crays-openclaw/tree/codex/source-sync-20261128) preserves additional source without installing or enabling it. Private links require repository access.

## Availability is specific to a journey

The PDFs describe the product direction and earlier engineering checkpoints. The current source includes multiple interfaces, consumer and skill components; this is more than a chat box. It is also not evidence that every skill or complete agent runtime is admitted on AWS.

The 28 November named-container inventory did not identify a standalone OpenClaw or Hermes container on the inspected host. A component can be embedded in another application, so that observation is not a global absence claim. Exact loaded versions and successful authorised user journeys require their own records.

[Product vision](../product-vision.md) · [Component inventory](../component-inventory.md) · [Services](README.md)
