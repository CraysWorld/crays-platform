# Network and decentralized communication

CRAYS has both a Net web application and a decentralized communication layer. These are different developer entry points: the website's hosting wrapper is not the implementation of the relay and blob services used by Personal/native communication.

## Follow the implementation

- [Net hosting composition](https://github.com/CraysWorld/crays-platform/blob/8704e6685a333ad14d75ddc931599863506a1b7d/hosting/net/README.md) links the retained application and its exact hosting relationship.
- [Original Net hosting wrapper](https://github.com/CraysWorld/crays-platform/blob/8704e6685a333ad14d75ddc931599863506a1b7d/hosting/net/server.mjs) is the CRAYS platform-side source.
- [Retained Net application source](https://github.com/CraysWorld/crays-web-codex/tree/2b81461e8e8b5ee6fbdb59e36215c4b574d235bf) remains in its existing repository.
- [Personal Nostr interaction receipts](https://github.com/CraysWorld/crays-platform/blob/main/apps/personal/source/src/NostrInteractionReceipts.tsx) is a captured application-side entry point.
- [Personal source guide](https://github.com/CraysWorld/crays-platform/blob/main/apps/personal/README.md) explains the scope of that frontend capture.

Existing original-source records substantiate Go relay and private Blossom services, with CRAYS group/fleet, policy/store, profile and private-history sources/tests. Nostr event transport, relay behavior, blob storage and application policies should be documented individually.

## Messages, calls, Stories and Reels

These are separate parts of the Personal experience. The network transports signed events; private messaging adds encryption and group membership; a call also needs a media connection; a Story or Reel needs publishing, playback and media storage.

| Component | Role and concrete source relationship |
| --- | --- |
| **Applesauce** | Nostr client helpers and event filtering; imported by the preserved messaging history implementation. |
| **Blossom** | Hash-addressed media storage and delivery. CRAYS retains a private Blossom implementation and access-policy sources; a media URL alone does not establish access rights. |
| **diVine** | Short-video/Reel application reference. The reviewed `divinevideo/divine-web` revision is `f27c4afd5719644660949a533d6f000c7e1a3524` (MPL-2.0); it is not a drop-in CRAYS Reel package. |
| **Khatru (fiatjaf)** | Relay framework in the CRAYS relay-fleet source. Its retained module is `fiatjaf.com/nostr v0.0.0-20261029141847-6cc50f1a5b58`; the fleet uses BoltDB/bbolt for persistent storage. |
| **Marmot / MDK and MLS** | Private-message and group-encryption implementations. The preserved CRAYS source distinguishes the original MDK engine/storage format from the earlier Marmot TypeScript path. |
| **NDK** | Nostr event/client library examined for Story and video data. The pinned 2.14.18 source review identifies `NDKStory` and `NDKVideo`; these are data APIs, not complete CRAYS viewers. |
| **Nospeak / Nostr WebRTC** | Calling reference. The CRAYS [call-signaling implementation](../../apps/personal/source/src/live-messaging/callSignaling.mjs) explicitly binds its examined wire format to Nospeak `e94a464`, uses `nostr-tools` and NIP-44 encryption, and transports offer/answer/ICE/hangup/reject signals. WebRTC media, permissions and call lifecycle remain separate. |
| **nostr-tools** | Event creation/verification, signing helpers and NIP-44 encryption in the messaging/calling source. |
| **Olas** | Story-editor, Blossom-upload and viewer reference, pinned to `380d6950197b18eb4a31e7d9ce5862255f4137d1`. CRAYS retains its own presentation, audience and expiry checks. |
| **Primal-derived applications** | Feed, profile and media interaction sources, alongside the CRAYS Explore application. |
| **WhiteNoise** | Private-conversation product/reference within the Marmot/MLS direction. WhiteNoise application code and the embeddable MDK/Marmot SDK have distinct source and licence boundaries. |

The original Story review also retains **Phosphor** as an expiring-post reference and **Nostube** as a video/embed reference. The native comparison retains **0xchat, Iris and Bitchat** as candidates. Research entries are not installed production services or automatic cross-client interoperability.

### How CRAYS connects them

- **Private conversations:** current account and conversation authority → signer and encrypted stores → Marmot/MDK → permitted relay transport. See [current browser MLS](../../apps/personal/source/src/live-messaging/currentBrowserMls.mjs), [MDK identity binding](../../apps/personal/source/src/live-messaging/mdkBrowserIdentity.mjs) and [storage-format selection](../../apps/personal/source/src/live-messaging/groupStorageFormat.mjs).
- **Voice/video calls:** authorised peer → encrypted Nostr signaling → WebRTC media connection → explicit call end and resource return. A delivered signal or a preview screen does not prove connected audio/video.
- **Stories:** media creation/upload → signed Story metadata → viewer with expiry, audience and private seen-state handling. The reviewed Olas/NDK path uses kind 23; public expiry does not guarantee deletion of third-party copies.
- **Reels:** short-video publication and playback, including kind 22 or addressable 34236 in the examined sources. Short-video identity and Story expiry are separate rules.
- **Relays and media:** Khatru event storage/query/broadcast and Blossom blob storage have separate policies. Relay authentication is not CRAYS membership, and a public-relay connection is not permission to read private groups.

The October source reviews identify exact reference revisions. They do not establish the latest upstream release or completion of the current authenticated customer journey. The 28 November AWS container observation separately found the existing private Blossom and original public-stock service processes; it did not run a new relay or media acceptance test.

## Work on this area

For Net website work, start with the application repository and hosting-composition guide. For communication work, start with the relevant frontend interaction and its actual protocol/provider boundary. Useful contributions include protocol contract documentation, synthetic group/access tests and exact source-to-executable records.

Keep public application configuration distinct from private keys, owner state and encrypted user content. A development relay/blob setup needs its own reviewed identities and storage; preserved production executable hashes do not supply that setup.

## Integration status

The Net application tree and wrapper have concrete GitHub source records. Relay/Blossom source and executable preservation is separately documented, and the current private-Blossom source differs from the earlier build334 source. Complete latest relay/broker publication, dependency notices and source-to-running-binary equality are therefore separate claims; neither the Net website nor the Personal frontend proves them on its own.

[Back to services](README.md)
