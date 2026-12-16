# First demo: take one document on a walk

**Goal:** prove the dock-to-pocket boundary before picking hardware or building an AI phone.

## Bench demo

1. Put two clearly labelled synthetic documents in a home archive: a mock train itinerary and an unrelated test letter.
2. While docked, select only the itinerary. Have the device read back what it will pack, then confirm. Transfer only that file; do not mirror the archive or export a search index.
3. Disconnect the pocket side from both the dock and the network. Ask it to read the itinerary aloud, then ask for the unrelated letter. It should read the first and say it does not have the second. Verify the pocket side holds no copy, metadata, or archive credentials for the unselected letter.
4. Redock. Offer to keep or discard any new notes, then clear the pocket package. Repeat the check: the device should no longer have access to the itinerary after clearing. An app-level clear is not a promise of forensic erasure.

## Scope

- Start with two local processes or two machines and dummy text. Model the split first, then add offline speech input and output.
- After the boundary works, test a tiny display with a **synthetic** QR ticket and a local scanner. Real railway tickets and door systems have their own integration requirements; a working demo QR code is not proof of compatibility.
- Later: optional text with adjustable reading pace, refreshable Braille output, standalone calling, and a hardware mic switch. Keep all of these accessible without adding a content feed.
- No real mailboxes, real credentials, child testing, or claims of production security in this prototype.
