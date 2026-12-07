# Invited Unraid Beta: supported manual installation and updates

This profile uses ordinary Unraid/Docker administration. It installs no privileged helper, protected view or automatic updater. Keep uploads/live recovery and the experimental backend off. Read the exact release manifest and checksum before use. Do not substitute a mutable image tag. Keep the complete release ZIP and its checksum alongside the matching image download. Its `vendor/` directory includes the actual vendor component inventory, full source archives, notices, external patches and original build recipes; `notices/` and `source/` retain the Go/core material record. These materials are an additional download and are not written into appdata or the unchanged runtime image; they contain the linked Go notices, exact FFmpeg vendor source, patches, packaging and vendor copyright. Do not redistribute the image without its matching materials. `FFMPEG-SOURCE.json` records source/version/checksum and the limits of the source record; separately sourced codec dependencies retain their own terms.

## Before starting a fresh installation

Use Unraid Linux/amd64 with owner-selected, separate appdata, backups, transcode and media directories. Confirm mounted storage is ready and paths point to the intended share. The fresh appdata must be unused; do not silently adopt another server's directory or copy Tower's identity/configuration. Keep existing installations' exact mappings during an upgrade.

Provide a trusted certificate chain and corresponding private key for your administration hostname at the selected `/config/tls/server.crt` and `/config/tls/server.key`. Files must be readable by UID99:GID100, with the key private. This manual profile neither obtains nor renews certificates. A certificate from a public CA or an independently trusted local CA is required; do not bypass certificate checks. Open `https://YOUR-CERTIFICATE-HOSTNAME:8920/admin` using the hostname covered by that certificate. This template deliberately omits Unraid’s IP-based WebUI shortcut: a DNS-only certificate does not authenticate an IP address. Do not bypass a name mismatch. The package publishes native HTTPS8920. Internal HTTP8096 is retained for container health; it is not an administration port in this template.

Read-only media is the default. Compatible Originals stream directly; generated sibling renditions require the owner to explicitly select the writable-media package. The installer never changes existing permissions. Separate backups do not imply a separate disk or off-host protection. Existing archives are not moved.

## First owner and remote account

Start only the exact pinned image. Confirm container health, then open the trusted HTTPS administration URL. Read the one-time setup token privately from that new container's logs and create your own local owner. Do not send the token or password to support.

Use People → Link Grayer: confirm your local owner password, sign in at the release-pinned Grayer service, review the account/server/return address, approve registration, return to the server and explicitly confirm the selected identity. Browser-return identity is not local password consent. No central developer admin token is used. A restart or expired confirmation requires fresh local consent. Existing registered servers keep their prior account-link path; legacy unregistered identities are held for separately reviewed migration, never rebound automatically.

Remote media transport requires an independently configured trusted public HTTPS route and compatible standalone gateway/connector configuration. Registration alone does not create DNS, a gateway, certificates or a reachable route. Use the supported remote setup documentation for that exact release and retain 2Mbps playback/20Mbps relay-download budgets. This prerequisite must be accepted before advertising remote Beta readiness. Do not place credentials in URLs, templates or support reports. No public administration exception is added to player Direct/relay routes.

Invite a viewer with only the intended libraries. Confirm remote sign-in/discovery and permitted catalogue/playback using the client-owned acceptance process. A directory entry never grants media permission; local library grants and revocation remain authoritative.

## Manual populated update and recovery

Preserve all appdata, backup, transcode, media and authentication mappings, user, settings and permission selections. Do not apply a fresh template over an existing instance. Keep the current image and matching maintenance executable.

Stop the server gracefully. Take a fresh full CURRENT-data backup, including database/WAL/SHM where retained, configuration/authentication, installation/authority keys, sync/watch/receipt continuity and prepared download metadata/assets. Independently verify its manifest/receipt before replacement; retain the backup bytes and receipt outside appdata. Compact encrypted snapshots alone do not replace this full stopped checkpoint.

Use the exact reviewed compatible pair; never run maintenance against live appdata concurrently. After start, verify health, compiled pair metadata, same identity/accounts/permissions, catalogue, history and downloads. Do not rescan or change baselines simply to make acceptance green.

If startup or acceptance fails, hold and diagnose. Once any new writes may exist, preserve a fresh verified CURRENT backup and prefer compatible forward repair. Never activate an older database to match an older executable; incompatible signed work remains unchanged and held. Do not clear caches, cancel downloads, reset/relink accounts or reinstall players to simplify recovery. Collect only redacted version/health/error categories for support.

This guide is a candidate procedure. Exact-image Linux/Docker fresh-install, populated-upgrade, remote/service compatibility, security and independent-host acceptance must pass before release to testers.

## Publisher material check

Packaging requires Python3.11 or newer and the exact reviewed runtime binding. Use the qualified `--vendor-materials-dir` with `--notices-dir`; missing components, changed source bytes, version/notice/patch mismatches and unresolved records refuse packaging before output creation. A failed copy leaves no final ZIP or checksum receipt. Do not publish `.partial` files or an output lacking `SHA256SUMS`. Only a genuine registry manifest digest may be used for the installer; the local image config ID is a separate identity.

The source offering includes 31 shipped vendor components and 17 declared source/header/build-support dependencies. Pinned submodule and DEPS archives identify their placement in the component table; external patches and inline edits are recorded with the original vendor recipe. Sources were acquired and checked, not built or executed. Two permissive components use notice/source snapshots of the vendor's floating branch; their original build commits and bit-identical reproduction are not claimed. The original licence, modification, attribution and patent limitations remain in the supplied texts. Packaging success is not a patent grant or final independent release approval.
