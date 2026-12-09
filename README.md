# Grayer for Unraid — invited Beta

Install the public Docker image with the matching digest-bound Unraid template. No Git checkout, source-code access or GitHub account is needed. Grayer's application source remains private; this repository contains only template/instruction metadata and required third-party licence/source materials.

Current invited release: **0.1.0-beta.20261208.4**, Linux/amd64, automatic trusted HTTPS, ordinary unprivileged Docker and manual updates. Download the template and matching materials from the versioned release:

[Grayer automatic-HTTPS Beta release](https://github.com/vwdewaal/grayer-unraid/releases/tag/0.1.0-beta.20261208.4)

Read INSTALL.md before applying the template. Choose your own separate config/backups/transcode paths and existing media folder. Fresh installation requires an unused appdata directory; updates preserve existing identity and mappings. Removing a container does not authorize deleting host media or appdata.

Enter the Unraid server's stable private LAN address, start the container, and follow its private secure setup URL using Grayer sign-in. No owner-provided certificate/key or DNS/CA credential is required. Use the generated HTTPS hostname through normal browser trust; never bypass certificate warnings or use an HTTP/IP admin fallback.

Automatic LAN HTTPS and remote transport are separate: remote access/sharing still requires its dedicated private gateway configuration and real-owner acceptance. First real-owner certificate issuance/trust/renewal, external-host/client acceptance and Unraid Apps catalogue submission/acceptance remain separately tracked. This is an invited prerelease, not a claim of completed public-store or universal-host acceptance.

The matching release ZIP contains the template, instructions, checksums, notices and third-party source/patch/recipe offering under their original terms and recorded limitations. Those materials are not needed for normal installation and do not expose Grayer implementation. Preserve all existing accounts, keys, sessions, media, history and downloads. Before a populated upgrade, take and independently verify a fresh full stopped CURRENT-data backup; preserve newer writes and use HOLD/forward repair rather than historical appdata rollback.

Uploads/live recovery remain off and the optional backend is deferred. No privileged updater, protected-view machinery or player installation is required for this package. Keep setup URLs, keys and tokens private.

The .4 release uses https://grayer.tv for central setup/sign-in and preserves the existing issuer/account lineage. The legacy central API remains available to registered servers. Real-owner browser/network onboarding acceptance remains pending; the main/default template is held until that gate passes. Use this versioned prerelease asset for the invited owner check.
