# Grayer automatic HTTPS — invited Unraid Beta

Use only the published, digest-bound release template with matching checksums/materials. A file or ZIP labelled DRAFT-NOT-INSTALLABLE is a review preview: do not apply it. Linux/amd64 and ordinary Docker only; manual updates. Grayer's implementation stays private. The public material offering is third-party licences/sources, not an application-source checkout. No GitHub account or Git checkout is needed to install.

## Fresh installation after publication and separate acceptance approval

1. Add the matching Grayer template. Choose an **unused** appdata folder, separate backups and transcode folders, and your existing media folder. Keep media read-only initially. Do not erase old server folders, backups or media. Removing a container is not permission to remove mapped host files.
2. Enter the Unraid server's stable private LAN IP in **Server LAN address**. Leave HTTPS at 8920 unless it conflicts; if changed, set **Published HTTPS port** to the same host-side port. No certificate/key files, CA token, router port-forward or privileged helper is needed for local automatic HTTPS.
3. Start Grayer. Open the secure setup URL shown in its private container log in a normal browser. Sign in to Grayer and approve only the matching server/reference. Keep setup URLs/tokens private. Do not enter local owner credentials into an IP/HTTP page or bypass a certificate warning.
4. Wait for the log's generated HTTPS URL. Open it from your LAN, complete the local-owner setup using the private first-run token if requested, and retain that generated URL. Certificate issuance and renewal are handled by Grayer; your browser must trust the hostname through its normal roots.
5. Stop on missing setup links, DNS/rebinding filtering, certificate warnings or unexpected account/setup prompts. Keep data intact and record only redacted status. Do not restart repeatedly to force certificate requests. A live local health response alone does not prove issuance or owner sign-in.

No HTTP admin port is published. The template has no IP-based WebUI shortcut before its generated hostname exists. Resolver/router DNS-rebinding policy can block private-address answers; that boundary needs real-network acceptance. No blanket DNS-security or TLS bypass is prescribed.

## Remote sharing

Automatic local HTTPS does not provision a remote relay/gateway. Remote Grayer account sign-in, local certificate approval and remote transport are distinct. The optional private configuration field stays blank until a dedicated gateway and its private configuration are separately provisioned. Do not reuse Tower's credentials, gateway tokens, issuer settings or another server's configuration. Remote sharing/catalogue/playback and revocation need separate real-owner acceptance. This release does not claim those checks merely because central setup is available.

## Existing installation/manual update

Do not apply fresh-install defaults over populated appdata. Keep the exact current container identity, issuer/authentication policy, account/session links, all original path mappings, media permissions, certificates/private config, and existing download/history data. Do not run two writers on the same appdata.

Before any replacement: gracefully stop the existing server; take a **fresh full CURRENT-data** backup covering appdata/auth/config/installation and authority keys, database/WAL/SHM and continuity/receipts/download metadata/prepared assets and required external registry state. Independently verify retained bytes, ownership/modes/timestamps and manifest/receipt on a disposable copy before cutover. Preserve external /backups and original media. An old backup or a manifest without bytes is insufficient.

The package does not authorize switching a working manual-TLS installation to automatic mode. Preserve manual TLS and its files unless a separately reviewed migration is approved. Existing schema23 and guarded recovery compatibility are inherited qualifications, not new live migration proof.

After startup can admit writes, any failure must HOLD for diagnosis/compatible forward repair. Take and independently verify a fresh CURRENT backup before repair. Never activate historical appdata/database to make an older executable accept it; older executables can reject signed revisions/schema. Retain incompatible queued events unchanged. Do not reset accounts, clear downloads/cache, rotate keys or replay old operators to force success.

## Support and limits

Retain exact image manifest digest, version, template checksum and redacted error/status. Do not share private keys/tokens, setup URLs, backups, full logs or account dumps. Uploads/live recovery remain OFF and the optional backend is deferred. This release does not add phone/player actions or privileged updater/boot/storage-view dependencies. First real-owner certificate trust, restart/renewal, remote onboarding and independent-host acceptance remain separately tracked; Unraid Apps submission/acceptance is pending.
