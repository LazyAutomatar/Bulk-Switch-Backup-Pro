# Capture manifest, snapshots and ZIP exports

Every backup run writes a capture manifest next to the per-device text files. It
records what was requested, which commands ran on each device, and how complete each
output is. **Private ZIP**, **Sharing ZIP** and **Save to Folder** export from that
manifest. This page describes the manifest fields and the export rules.

## Which commands run

With **Auto-detect**, the collector identifies each device first and then runs the
command set for its platform. **Command Reference → Supported device platforms**
lists every set. The four named Cisco templates are read-only starting points and
adapt to the detected device in the same way; a device whose OS is not recognized
gets no automatic commands. Only **Custom CLI Command Script** runs exactly the
commands you enter, including on unrecognized devices.

Stack commands (`show switch …`) run only on recognized StackWise-capable Cisco
models: Catalyst 9200/9300 and the 2960-X/S, 3650, 3750 and 3850 families. They are
skipped on unknown models, C1000, C9500, Small Business/CBS and other OS families.
Unsupported or unauthorized responses stay visible in the results. Model detection
does not certify every firmware variant.

Access point plans include `show version`, inventory, running configuration,
wired-interface output, CAPWAP RCB, CAPWAP client configuration and radio-controller
output. If one CAPWAP command fails, the other AP evidence is still collected.
`show version` is exported as an ordinary command block as well as identity evidence.

`write memory` (or the platform's equivalent) is sent only when **Write
running-config to startup** is enabled for the run.

## Manifest fields

`capture-manifest.json` uses schema version 1. Besides the application, timestamps,
requested targets, selected profile, device IP/hostname/platform/type/profile,
identity evidence, status/reason, configuration/save flags, output filename,
commands, stages and attempts, it records:

| Level | Fields and meaning |
| --- | --- |
| Run | `snapshotId`, `collectorVersion`, `commandProfileVersion`, `collectionPurpose`, `counterRateSampling`, `exportKind` |
| Device | `snapshotId`, `deviceId`, `identityBasis`, `family`, `serialNumber`, `chassisId`, `model`, `role`, `members`, `uplinkDevice`, `uplinkPort` |
| Device collection | `collectionStartedAtUtc`, `collectionCompletedAtUtc`, monotonic `durationMilliseconds`, `completeness`, `snapshotFile`, `outputSha256` |
| Command | `command`, `requestedCommand`, `canonicalCommand`, `startedAtUtc`, `completedAtUtc`, `durationMilliseconds`, `outcome`, `completeness`, `completionCheck` |
| Attempt | actual `command`, `capturedAtUtc`, `status`, `reason`, UTC start/end, monotonic duration, `outcome`, `completeness`, `promptReceived`, and the exact `rawOutput` |

Runs from the desktop app record `collectionPurpose` as `Configuration Backup` and
`counterRateSampling` as `false`. `collectorVersion` is the application version.
`exportKind` is `privateRaw` for the raw capture and Private ZIP, and
`redactedSharing` for a Sharing ZIP.

`family` is `switch`, `router`, `wlc` or `ap` when identified. Hardware fields and
active/standby/stack roles come only from the device's own output; unknown values
stay null. The management IP identifies a collection target independently of its
filename or hostname. Serial and chassis fields allow hardware correlation, and two
controllers that share a hostname remain separate targets. Do not merge records by
hostname.

## Outcomes and completeness

Command outcomes are `accepted`, `unsupported`, `unauthorized`, `timedOut`,
`truncated`, `empty`, `failed`, `cancelled` and `notAttempted`. Accepted syntax alone
does not mean complete output: the response must end at the device prompt, be
non-empty, and show no rejection or truncation. IOS/IOS-XE and Catalyst 9800 running
configurations must also end with the `end` marker. `completionCheck` records which
check applied. These are CLI framing checks, not a guarantee that the device
reported every internal object. Output above 32 MiB for one command is recorded as
`truncated`.

Attempt output is kept exactly as received, including the command echo, prompt and
terminal control characters; the text files add framing around it. The requested
command is recorded separately from any fallback syntax actually sent, and output is
never relabeled as a different command. Command durations include a reconnect when
one was needed before the attempt; a command's duration is the sum of its attempts.

## Snapshot isolation

Each run gets a new ID. Its text files are copied into an immutable
`.capture/snapshots/<snapshotId>/` folder together with a manifest and SHA-256
hashes, and `.capture/capture-manifest.json` points to the latest run. ZIP export
reads only the files that snapshot references and verifies their hashes. It refuses
mixed IDs and unfinalized or changed files, and it never substitutes an older
configuration for a failed current capture. Concurrent runs cannot share a
destination folder.

Failed, unreachable, skipped and discovered-but-unattempted targets stay in the
manifest even when no text file exists. Older folders without a manifest are
exported as before and labelled unverified.

## Private and Sharing exports

Nothing is uploaded by either export.

**Private ZIP** contains the raw configuration and evidence. Session and snapshot
folders, raw files and ZIPs are created readable by the current user only (Windows
ACLs, or owner-only permissions on macOS and Linux). **Save to Folder** creates a
separate private folder for each export.

**Sharing ZIP** creates a separate copy and redacts recognized secrets from both the
text files and the manifest strings: passwords, enable secrets, SNMP communities and
SNMPv3 authentication/privacy keys, TACACS/RADIUS keys, OSPF/IS-IS authentication
keys, ISAKMP keys, wireless pre-shared keys and PEM private-key blocks. A repeated
secret gets the same opaque token throughout one export; the token key is random for
each export and is never written out. Device names, addresses, serial numbers, ports,
VLANs, spanning-tree settings and link relationships are intentionally kept. The raw
snapshot is unchanged, and the hashes in the exported manifest describe the exported
text.

This is secret redaction, not topology anonymization. Review vendor-specific secret
formats and free-text descriptions before sharing outside your team. The exporter
does not claim to find arbitrary secrets in prose or in unknown command dialects.
