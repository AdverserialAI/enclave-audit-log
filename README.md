# Adverserial AI — Continuous Enclave Audit Log

This repository is the public, append-only transparency ledger maintained by the **Adverserial AI 24/7 Enclave Watchdog**.

Every 15 minutes, the watchdog independently verifies:
1. **CVM Gateway (`https://api.adverserial.ai/attestation`)** — Intel TDX quote, RTMR3 `compose-hash`, `app-id`, `os-image-hash`, TLS SPKI binding, receipt signing key (`kid`), NVIDIA NRAS GPU evidence, and all 3 attested models (`adverserial/cyberseek`, `adverserial/cyberglm`, `adverserial/cyberkimi`) against the Rekor-signed policy at `https://verify.adverserial.ai/policies/production.json`.
2. **GPU TEE Inference Enclaves** — Hardware-proven Intel TDX + NVIDIA Confidential Computing measurements (`tee_attested=hardware_proven`, `gpu_attested=hardware_proven`, `tcb_status=UpToDate`, `gpu_cc_mode=on`, `hotplug_off=true`, `tdx_debug_mode=false`, `production_os_image=true`), pinned `compose_hash`, `app_id`, `os_image_hash`, and KMS Root CA public key fingerprints across all 3 models.

Every audit tick appends a hash-chained entry (`prev_entry_sha256` -> `entry_sha256`) to `audit/watchdog-chain.jsonl`, updates `audit/latest.json`, and signs both files with **Sigstore keyless OIDC** (permanently recorded in the public Rekor transparency log).

## Public Endpoints
- Latest signed audit snapshot: `https://verify.adverserial.ai/audit/latest.json`
- Latest Sigstore/Rekor bundle: `https://verify.adverserial.ai/audit/latest.json.sigstore.json`
- Append-only hash chain: `https://verify.adverserial.ai/audit/watchdog-chain.jsonl`
- Chain Sigstore/Rekor bundle: `https://verify.adverserial.ai/audit/watchdog-chain.jsonl.sigstore.json`

## Independent Verification
```bash
curl -fsSLO https://verify.adverserial.ai/audit/latest.json
curl -fsSLO https://verify.adverserial.ai/audit/latest.json.sigstore.json

cosign verify-blob \
  --bundle latest.json.sigstore.json \
  --certificate-identity "https://github.com/AdverserialAI/adverserial-enclave-watchdog/.github/workflows/watchdog.yml@refs/heads/main" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  latest.json
```
