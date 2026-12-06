# Server Specifications

This document outlines the hardware and software specifications of the managed VPS.

## Hardware

- **Architecture:** ARM64 (aarch64)
- **CPU:** 4 vCPUs (ARM Neoverse-N1)
- **RAM:** 8 GB Total (7.5Gi usable)
- **Storage:** ~80 GB Total (75G root partition)
  - `/`: 75G (ext4 presumably)
  - Swap: None active

## Software (Verified 2026-12-06)

- **Operating System:** Ubuntu 26.04.1 LTS (Resolute Raccoon)
- **Kernel:** Linux 7.0.0-44-generic
- **Container Runtime:** Docker Engine 29.10.1, Compose 5.8.1, containerd 2.4.2 (Ubuntu 26.04 packages)
- **Host Dependencies:** systemd 259.9, OpenSSH 10.2p1, Python 3.14.4
- **Security:** Fail2Ban enabled (SSH protection)
- **Public IP:** Stored in .env

## Applications

| Service | Version |
| --- | --- |
| Immich server and ARMNN machine learning | 3.4.2 |
| Mealie | 3.32.0 |
| Karakeep | 0.36.0 |
| Vikunja | 2.8.0 |
| Multica frontend and backend | 0.14.1 |
| Caddy | 2.11.9 |
| Immich Valkey | 9.1.2 |
| Multica PostgreSQL | 17.12 with pgvector |
| Immich PostgreSQL | 14.19, VectorChord 0.4.3 (upstream-pinned image) |
| Karakeep Meilisearch | 1.55.1 |

Docker waits for the CIFS Storage Box mount before starting. The existing photo
library is stored at `/mnt/storage-box/immich-library`; application databases are
stored on local disk.
